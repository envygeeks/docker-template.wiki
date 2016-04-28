A basic repository consists of a master `opt.yml` file that can hold data for all Docker repositories, and `opt.yml` files within each Docker repository. An example layout would be:

## Normal/Rootfs

* `opts.yml`
* `repos/example/`
  * `Dockerfile`
  * `README.md`
  * `opt.yml`
  * `copy/`
    * `tag/example/`
      * `file1`
      * `file2`
    * `group/example/`
      * `file1`
      * `file2`
    * `all/`
      * `file1`
      * `file2`

## Normal Projects
* `projectfile1`
* `projectfile2`
* `docker/`
  * `template.yml`
  * `compose.yml`
  * `copy/`
    * `tag/example/`
      * `file1`
      * `file2`
    * `group/example/`
      * `file1`
      * `file2`
    * `all/`
      * `file1`
      * `file2`

# Repositories

Every Docker repository consists of an `opts.yml` file, a `Dockerfile` (if normal) or a `rootfs.erb` if scratch (depending on if you choose to use default templates.) and a `copy` folder if you wish to serve data to the image you are creating. For more information see [LINK](https://github.com/envygeeks) and view the example below:

* `Dockerfile`
* `README.md`
* `opt.yml`
* `copy/`
  * `tag/example/`
    * `file1`
    * `file2`
  * `group/example/`
    * `file1`
    * `file2`
  * `all/`
    * `file1`
    * `file2`

# Projects

A Docker template Project takes a different organization stance, you have a `docker` folder and a `docker/template.yml` that acts as your `opts.yml`.  There is no global `template.yml` or `opts.yml` and one is never tried to be read.  In addition to the aforementioned, you `docker` is your root, so if you have any extra files (like startup files) you would as normal place those inside of the `copy/` folder but within your `docker/` folder as it's your repository root. You also have a `Dockerfile` in the project root.  ***Docker Template Projects do not support Rootfs images.***