In this section, we describe how engines are integrated into the workflow for benchmarking. Although each engine has its specific challenge, we will demonstrate how we integrate [FedX](https://github.com/Yotlan/FedX/blob/master/src/main/java/org/example/FedX.java).

# General workflow

1. Build engine project (e.g. `mvn clean install`) using method prerequisites
2. Generate the configuration file required by the engine (e.g. [generate_config_file method from fedx.py](../blob/main/rsfb/engines/fedx.py))
3. Execute query on the engine
4. Retrieve result, source selection, and metrics
5. Transform raw result file into CSV result file like [Virtuoso](https://github.com/openlink/virtuoso-opensource) result file
6. Transform the raw source selection file into CSV source selection file like [Virtuoso](https://github.com/openlink/virtuoso-opensource) result file of a provenance query
7. Create a **stats.csv** file
8. Since the batch is **terminated**, merge all metrics together
9. Return to step 1 from the next batch
10. If we have no batch left, merge all batch metrics together

# Prepare your engine


- One of the easiest ways to integrate your engine into Snakemake workflow is to use [RDF4J](https://github.com/eclipse/rdf4j). 
- Engines are required to produce the following files
   - results.txt
   - source_selection.txt
   - source_selection_time.txt
   - planning_time.txt
   - execution_time.txt
   - query_plan.txt
   - error.txt (Optional and only if the query failed during execution or timeout)
      - For settings the timeout with [RDF4J](https://github.com/eclipse/rdf4j) you can simply use the method `TupleQuery.setMaxExecutionTime(timeout_in_ms)` after you calls the method `prepareTupleQuery`
- Create the file query_plan.txt 
   - With [RDF4J](https://github.com/eclipse/rdf4j), when you use the method `prepareTupleQuery` you can write the result of this method, who was a TupleQuery object, into the file query_plan.txt, who's needed by Snakemake workflow. 
- Create the file source_selection.txt
   - You need to find where your engine assigns StatementPattern with StatementSource. In most cases, even if your engine uses a data summary, so your engine prunes sources before assigning them to StatementPattern, all the assigning job is done when you use the ASK query to ask if a specific endpoint has a specific triple pattern. In [RDF4J](https://github.com/eclipse/rdf4j), you can search where your engine calls the method `prepareBooleanQuery` (who's the method assigned to ASK queries) and made the change of `ASK {...}` to `SELECT * WHERE {...} LIMIT 1` and take care to return the result of `TupleQuery.hasNext()`
- Create the file source_selection_time.txt
   - After you find where the engine does the source selection, you can simply use `System.currentTimeMillis()` before and after the execution of the source selection, and write it into source_selection_time.txt file (who's in the same folder as stats.csv will be).
- Create the file planning_time.txt
   - You need to find where your engine makes the plan of the query. In most cases, the plan is done before the execution of the query, and after the source selection.
- Create the file execution_time.txt
   - After you use `prepareTupleQuery` and `setMaxExecutionTime`, before and after you use `evaluate` method on the result TupleQuery, **and after you retrieve the result**, you can use `System.currentTimeMillis()` and write it into execution_time.txt.
      - To avoid use of while loop with `TupleQuery.hasNext()`, you can simply specify in the evaluate method a ResultHandler. It recommended to use the `SPARQLResultsCSVWriter`. Below you can see an example of who to use `SPARQLResultsCSVWriter` with a try resource
```java
try (OutputStream resultOutputStream = new FileOutputStream(resultfile)) {
	tupleQuery.evaluate(new SPARQLResultsCSVWriter(resultOutputStream));
	long runTime = System.currentTimeMillis() - startTime;

	try (BufferedWriter execTimeWriter = new BufferedWriter(new FileWriter(execTimeFile))) {
		execTimeWriter.write(String.valueOf(runTime));
	}
} catch (QueryInterruptedException e) {
	if (e.getMessage().equals("Query evaluation took too long")) {
		try (BufferedWriter exceptionWriter = new BufferedWriter(new FileWriter(errorFile))) {
			exceptionWriter.write("timeout");
		}
	}
}
```
> When you want to write something, it's recommended to use a try resource (basically a try-catch handler) and a `BufferedWriter` because it can write in a concurrence environment, and so avoid concurrency problems.
- Create the file results.txt
   - As we see earlier, you can use a while loop with `hasNext()` method, or you can use a more simple way with `SPARQLResultsCSVWriter` with an `OutputStream` in parameters, which is just a `FileOutputStream`.
- Create the file error.txt
   - As we see earlier, you can write the reason for the failure of the query in a file, and then the Python scripts write it into stats.csv file, instead of execution_time which is null because of the failure.

# Integrate your engine into Snakemake workflow:

- Register your engines as submodules:
```bash
cd engines
git submodule add <link_to_your_repo>
```

- Update `config.yaml` and provide key/value pair if needed:

```yaml
evaluation:
  n_attempts: 4
  timeout: 600
  engines:
    fedx:
      dir: "engines/FedX/target"
    ...
    <your_engine>:
      <keyN>: <valueN>
```
> Timeout value is in milliseconds

- Make `<your_engine>.py`:

```bash
cd rsfb/engines/
cp TemplateEngine.py <your_engine>.py
```

- Then you need to integrate all the following method
   - prerequisites(eval_config)
      - eval_config is the parameters for the YAML configuration file
      - Build the engine project for example:
```python
app_config = load_config(eval_config)["evaluation"]["engines"]["fedx"]
app = app_config["dir"]
jar = os.path.join(app, "FedX-1.0-SNAPSHOT.jar")
lib = os.path.join(app, "lib/*")
oldcwd = os.getcwd()
os.chdir(Path(app).parent)
os.system("mvn clean && mvn install dependency:copy-dependencies package")
os.chdir(oldcwd)
```
> You need to write this line before `from utils import load_config`

   - generate_config_file(ctx: click.Context, datafiles, outfile, eval_config, batch_id, endpoint)
      - datafiles are the parameters for all the .nq files generated by the [generator phase](https://github.com/mhoangvslev/FedShop/wiki/FedShop-Data-Generator)
      - outfile is the parameters for the file used by the engine for the configuration (e.g. In the case of FedX, you need to create a configuration file that redirects an endpoint to a named graph, so like that FedX treats all the named graph as a single endpoint)
      - eval_config is the parameters for the YAML configuration file
      - batch_id is the parameters corresponding to the current batch ID that runs
      - endpoint is the SPARQL endpoint without any parameters
      - Below is an example of a FedX configuration file
```turtle
@prefix sd: <http://www.w3.org/ns/sparql-service-description#> .
@prefix fedx: <http://rdf4j.org/config/federation#> .

<http://www.vendor0.fr/> a sd:Service ;
    fedx:store "SPARQLEndpoint";
    sd:endpoint "http://localhost:8080/sparql/?default-graph-uri=http://www.vendor0.fr/";
    fedx:supportsASKQueries false . 
```
> You need to specify to not use ASK queries in the case you use [Virtuoso](https://github.com/openlink/virtuoso-opensource) because, in version 7+, it does not accept any more ASK query, but only Tuple query. So to ask Virtuoso if they have a certain triple, a Tuple query like the following example is necessary
> ```sparql
> SELECT * { ?s ?p ?o } LIMIT 1
> ```
> Where `?s`, `?p`, and `?o` can be replaced by what the engine wants to ask specifically
   - run_benchmark(ctx: click.Context, eval_config, engine_config, query, out_result, out_source_selection, query_plan, stats, force_source_selection, batch_id, noexec)
      - eval_config is the parameters for the YAML configuration file
      - engine_config is the configuration file created with the generate_config_file method
      - query is the query we want to execute
      - out_result is the file we want to write in the result of the query we execute
      - out_source_selection is the file we want to write in the source selection the engine does for the executed query (and for each triples patterns)
      - query_plan is the file we want to write in the query plan the engine chooses to execute
      - stats is the file we want to write all the metrics we want to evaluate and compare with other engines
      - force_source_selection is the CSV file we put to force the source selection with only FedX (e.g. [fedx_tpwss.py](../blob/main/rsfb/engines/fedx_tpwss.py))
      - batch_id is the current batch id who execute the query
      - noexec is a boolean to choose if we want to execute the query or not. The goal of this parameters is to just retrieve some metrics like number of ask, source, ...
      - Below is an example of implementation of the run_benchmark method
```python
config = load_config(eval_config)
app_config = config["evaluation"]["engines"]["fedx"]
app = app_config["dir"]
jar = os.path.join(app, "FedX-1.0-SNAPSHOT.jar")
lib = os.path.join(app, "lib/*")
timeout = int(config["evaluation"]["timeout"])

args = [engine_config, query, out_result, out_source_selection, query_plan, str(timeout), force_source_selection]
args = " ".join(args)
cmd = f'java -classpath "{jar}:{lib}" org.example.FedX {args}'.strip()
    
fedx_proc = subprocess.Popen(cmd, shell=True, stdout=subprocess.DEVNULL, stderr=subprocess.STDOUT)
try:        
    fedx_proc.wait(timeout)
    if fedx_proc.returncode == 0:
        logger.info(f"{query} benchmarked sucessfully")
        if os.stat(out_result).st_size == 0:
            logger.error(f"{query} yield no results!")
            write_empty_result(out_result)
            raise RuntimeError(f"{query} yield no results!")
        create_stats(stats)
    else:
        logger.error(f"{query} reported error")    
        write_empty_result(out_result)
        if not os.path.exists(stats):
            create_stats(stats, "error_runtime")                  
except subprocess.TimeoutExpired: 
    logger.exception(f"{query} timed out!")
    create_stats(stats, "timeout")
    write_empty_result(out_result)                   
finally:
    os.system('pkill -9 -f "FedX-1.0-SNAPSHOT.jar"')
```
> To use the logger and write_empty_result, create_stats and load_config methods, you need to write these lines before
> ```python
> from utils import load_config, rsfb_logger, str2n3, write_empty_result, create_stats
> logger = rsfb_logger(Path(__file__).name)
> ```
> Moreover, when you create your Python subprocess, it's important to set the STDOUT to `/dev/null` by assigning STDOUT to subprocess.DEVNULL and you can simply redirect the STDERR listener to STDOUT (so to `/dev/null`) by assigning STDERR to subprocess.STDOUT
   - transform_results(infile, outfile)
      - infile is the original result file
      - outfile is the CSV file that the workflow wants to have
      - Below is an example of the implementation of the method
```python
if os.stat(infile).st_size == 0:
    Path(outfile).touch()
    return
            
with open(infile, "r") as in_fs:
    records = []
    for line in in_fs.readlines():            
        bindings = re.sub(r"(\[|\])", "", line.strip()).split(";")
        record = dict()
        for binding in bindings:
            b = binding.split("=")
            key = b[0]
            value = "".join(b[1:])
            value = re.sub(r"\"(.*)\"(\^\^|@).*", r"\1", value)
            value = value.replace('"', "")
            record[key] = value
        records.append(record)
            
    result = pd.DataFrame.from_records(records)
    result.to_csv(outfile, index=False)
```
> All the above method do is to make a CSV version of the raw result FedX can give

   - transform_provenance(infile, outfile, prefix_cache)
      - infile is the original source selection file
      - outfile is the CSV file that the workflow wants to have
      - prefix_cache is a JSON file that can links a full subject, predicate, or object to his shortened version
      - Below is an example of the implementation of the method
```python
in_df = pd.read_csv(infile)
    
with open(prefix_cache, "r") as prefix_cache_fs, open(os.path.join(Path(prefix_cache).parent, "provenance.sparql.comp"), "r") as comp_fs:
    prefix2alias = json.load(prefix_cache_fs)    
    composition = json.load(comp_fs)
    inv_composition = {f"{' '.join(v)}": k for k, v in composition.items()}
                        
    in_df["triple"] = in_df["triple"].apply(extract_triple)
    in_df["tp_name"] = in_df["triple"].apply(lookup_composition)
    in_df["tp_number"] = in_df["tp_name"].str.replace("tp", "", regex=False).astype(int)
    in_df.sort_values("tp_number", inplace=True)
    in_df["source_selection"] = in_df["source_selection"].apply(extract_source_selection)

    # If unequal length (as in union, optional), fill with nan
    max_length = in_df["source_selection"].apply(len).max()
    in_df["source_selection"] = in_df["source_selection"].apply(pad)
        
    out_df = in_df.set_index("tp_name")["source_selection"] \
        .to_frame().T \
        .apply(pd.Series.explode) \
        .reset_index(drop=True) 
    out_df.to_csv(outfile, index=False
```
> All the method above do is convert a result file that looks like a map of StatementPattern links to StatementSource to a CSV file we can fully exploit. Moreover, below you can see an example of a CSV file created by the method above:
> ```csv
> tp1,tp2,tp3
> http://www.vendor0.fr/,http://www.vendor6.fr/,http://www.ratingsite2.fr/
> ```
- The full implementation of FedX's Python method is available [here](../blob/main/rsfb/engines/fedx.py)

- Engines are required to produce the following files
   - results.csv
   - source_selection.csv
   - query_plan.txt
   - stats.csv