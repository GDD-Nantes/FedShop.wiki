# General Workflow
![rulegraph_batch1](https://user-images.githubusercontent.com/19567683/205608280-ea019e29-cc3f-4822-a593-c60f684a876b.png)

# Explanation
- `start_generator_container`: start a `watdiv` docker container in standby mode. This is to avoid the hassle of compiling and installing `watdiv`. You have to configure `volume` in `docker-compose.yml` to point to your dataset folder (e.g `bsbm`).

- `generate_<autonomous component>`: generate every  `<autonomous component>` (e.g `vendor`, `product` and `reviewer` in `bsbm`). In this step, 
