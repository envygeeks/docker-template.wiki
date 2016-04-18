A basic repository consists of a master `opt.yml` file that can hold data for all Docker repositories, and `opt.yml` files within each Docker repository. An example layout would be:

```
opts.yml
repos/<image>/
  ├─ Dockerfile
  ├─ README.md
  ├─ opt.yml
  ├─ copy/
  │    ├─ tag/<name>/
  │    │    ├─ file1
  │    │    ├─ file2
  │    ├─ group/<name>/
  │    │    ├─ file1
  │    │    ├─ file2
  │    ├─ all/
  │    │    ├─ file1
  │    │    ├─ file2
```

# Repositories

Every Docker repository consists of an `opts.yml` file, a `Dockerfile` (if normal) or a `rootfs.erb` if scratch (depending on if you choose to use default templates.) and a `copy` folder if you wish to serve data to the image you are creating. For more information see [LINK](https://github.com/envygeeks) and view the example below:

```
Dockerfile
README.md
opt.yml
copy/
  ├─ tag/<name>/
  │    ├─ file1
  │    ├─ file2
  ├─ group/<name>/
  │    ├─ file1
  │    ├─ file2
  ├─ all/
  │    ├─ file1
  │    ├─ file2
```