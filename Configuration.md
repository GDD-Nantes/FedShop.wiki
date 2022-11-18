The config allows users to control the cardinality of instances, defined in the templates (see [Template](https://github.com/mhoangvslev/RSFB/wiki/BSBM-dataset#template)).

It is a yaml file, with some specific features.

```yaml
product:
  template: "bsbm-product.template"
  scale_factor: 1
  params:
    # type
    product_id: 100
    producer_n: 200
    feature_n: 70
    prod_type: 60
    # pgroup
    # assocation

vendor:
  template: "bsbm-vendor.template"
  scale_factor: 1
  params:
    product_n: ${product.params.product_id} # Reuse the same number in "product" section
    offer_n: 50
    #vendor_n: 10
```