# tika-docker <!--- update this once we migrate to github actions(?) [![Build Status](https://api.travis-ci.com/apache/tika-docker.svg?branch=master)](https://travis-ci.com/github/apache/tika-docker) -->

This repo is used to create convenience _Docker_ images for _Apache Tika Server_ published as [apache/tika](https://hub.docker.com/r/apache/tika) on _DockerHub_ by the [Apache Tika](http://tika.apache.org) Dev team.

The images create a functional _Apache Tika Server_ instance, based on the latest _Ubuntu_ image, running the appropriate version's server on port `9998` using _Java 8_ (until version `1.20`), _Java 11_ (`1.21` and `1.24.1`), _Java 14_ (until `1.27`/`2.0.0`), _Java 16_ (for `2.1.0`), and _Java 17 LTS_ for newer versions.

There is a minimal version, which contains only _Apache Tika_ and its core dependencies, and a full version, which also includes dependencies for the [**GDAL**](https://cwiki.apache.org/confluence/display/TIKA/TikaGDAL) and [**Tesseract** OCR](https://cwiki.apache.org/confluence/display/TIKA/TikaOCR) parsers. To balance showing functionality versus the size of the full image, this file currently installs the _language packs_ for the following languages:

- English
- French
- German
- Italian
- Spanish
- Japanese

To install more languages simply update the `apt-get` command to include the package containing the language you required, or include your own custom packs using an `ADD` command.

## Available Tags

Below are the most recent `3.x` series tags:

- `latest`, `3.2.3.0`: Apache Tika Server 3.2.3.0 (Minimal)
- `latest-full`, `3.2.3.0-full`: Apache Tika Server 3.2.3.0 (Full)
- `3.2.3.0`, `3.2.3.0`: Apache Tika Server 3.2.3.0 (Minimal)
- `3.2.3.0`, `3.2.3.0-full`: Apache Tika Server 3.2.3.0 (Full)
- `3.2.2.0`, `3.2.2.0`: Apache Tika Server 3.2.2.0 (Minimal)
- `3.2.2.0`, `3.2.2.0-full`: Apache Tika Server 3.2.2.0 (Full)
- `3.2.1.0`, `3.2.1.0`: Apache Tika Server 3.2.1.0 (Minimal)
- `3.2.1.0`, `3.2.1.0-full`: Apache Tika Server 3.2.1.0 (Full)
- `3.2.0.0`, `3.2.0.0`: Apache Tika Server 3.2.0.0 (Minimal)
- `3.2.0.0`, `3.2.0.0-full`: Apache Tika Server 3.2.0.0 (Full)
- `3.1.0.0`, `3.1.0.0`: Apache Tika Server 3.1.0.0 (Minimal)
- `3.1.0.0`, `3.1.0.0-full`: Apache Tika Server 3.1.0.0 (Full)
- `3.0.0.0`, `3.0.0.0`: Apache Tika Server 3.0.0.0 (Minimal)
- `3.0.0.0`, `3.0.0.0-full`: Apache Tika Server 3.0.0.0 (Full)
- `3.0.0.0-BETA2`, `3.0.0.0-BETA2`: Apache Tika Server 3.0.0.0-BETA2 (Minimal)
- `3.0.0.0-BETA2`, `3.0.0.0-BETA2-full`: Apache Tika Server 3.0.0.0-BETA2 (Full)
- `2.9.2.1`, `2.9.2.1`: Apache Tika Server 2.9.2.1 (Minimal)
- `2.9.2.1`, `2.9.2.1-full`: Apache Tika Server 2.9.2.1 (Full)
- `2.9.2.0`, `2.9.2.0`: Apache Tika Server 2.9.2.0 (Minimal)
- `2.9.2.0`, `2.9.2.0-full`: Apache Tika Server 2.9.2.0 (Full)
- `2.9.1.0`, `2.9.1.0`: Apache Tika Server 2.9.1.0 (Minimal)
- `2.9.1.0`, `2.9.1.0-full`: Apache Tika Server 2.9.1.0 (Full)
- `2.9.0.0`, `2.9.0.0`: Apache Tika Server 2.9.0.0 (Minimal)
- `2.9.0.0`, `2.9.0.0-full`: Apache Tika Server 2.9.0.0 (Full)
- `2.8.0.0`, `2.8.0.0`: Apache Tika Server 2.8.0.0 (Minimal)
- `2.8.0.0`, `2.8.0.0-full`: Apache Tika Server 2.8.0.0 (Full)
- `2.7.0.1`, `2.7.0.1`: Apache Tika Server 2.7.0.1 (Minimal)
- `2.7.0.1`, `2.7.0.1-full`: Apache Tika Server 2.7.0.1 (Full)
- `2.7.0.0`, `2.7.0.0`: Apache Tika Server 2.7.0.0 (Minimal)
- `2.7.0.0`, `2.7.0.0-full`: Apache Tika Server 2.7.0.0 (Full)
- `2.6.0.1`: Apache Tika Server 2.6.0.1 (Minimal)
- `2.6.0.1-full`: Apache Tika Server 2.6.0.1 (Full)
- `2.6.0.0`: Apache Tika Server 2.6.0.0 (Minimal)
- `2.6.0.0-full`: Apache Tika Server 2.6.0.0 (Full)
- `2.5.0.2`: Apache Tika Server 2.5.0.2 (Minimal)
- `2.5.0.2-full`: Apache Tika Server 2.5.0.2 (Full)
- `2.5.0.1`: Apache Tika Server 2.5.0.1 (Minimal)
- `2.5.0.1-full`: Apache Tika Server 2.5.0.1 (Full)
- `2.5.0`: Apache Tika Server 2.5.0 (Minimal)
- `2.5.0-full`: Apache Tika Server 2.5.0 (Full)
- `2.4.1`: Apache Tika Server 2.4.1 (Minimal)
- `2.4.1-full`: Apache Tika Server 2.4.1 (Full)
- `2.4.0`: Apache Tika Server 2.4.0 (Minimal)
- `2.4.0-full`: Apache Tika Server 2.4.0 (Full)
- `2.3.0`: Apache Tika Server 2.3.0 (Minimal)
- `2.3.0-full`: Apache Tika Server 2.3.0 (Full)
- `2.2.1`: Apache Tika Server 2.2.1 (Minimal)
- `2.2.1-full`: Apache Tika Server 2.2.1 (Full)

Below are the most recent `1.x` series tags.

**Note**: As of 30 September 2022, the `1.x branch` is no longer supported.

- `1.28.5`: Apache Tika Server 1.28.5 (Minimal)
- `1.28.5-full`: Apache Tika Server 1.28.5 (Full)
- `1.28.4`: Apache Tika Server 1.28.4 (Minimal)
- `1.28.4-full`: Apache Tika Server 1.28.4 (Full)
- `1.28.3`: Apache Tika Server 1.28.3 (Minimal)
- `1.28.3-full`: Apache Tika Server 1.28.3 (Full)
- `1.28.2`: Apache Tika Server 1.28.2 (Minimal)
- `1.28.2-full`: Apache Tika Server 1.28.2 (Full)
- `1.28.1`: Apache Tika Server 1.28.1 (Minimal)
- `1.28.1-full`: Apache Tika Server 1.28.1 (Full)

You can see a full set of tags for historical versions [here](https://hub.docker.com/r/apache/tika/tags?page=1&ordering=last_updated).

## Supported Platforms

The _Docker_ images are published as multi-platform images supporting the following architectures:

- `linux/amd64` - 64-bit x86 processors (Intel/AMD)
- `linux/arm/v7` - 32-bit ARM processors
- `linux/arm64/v8` - 64-bit ARM processors (Apple Silicon, AWS Graviton, etc.)
- `linux/s390x` - IBM System z mainframes

_Docker_ will automatically pull the correct image for your platform when you use `docker pull` or `docker run`.

## Usage

### Default

You can pull down the version you would like by issuing the following command:

```bash
$ docker pull apache/tika:<tag>
```

Then, to run the container, execute the following command:

```bash
$ docker run -d -p 127.0.0.1:9998:9998 apache/tika:<tag>
```

where `<tag>` is the _DockerHub_ tag corresponding to the _Apache Tika Server_ version - e.g. `1.23`, `1.22`, `1.23-full`, `1.22-full`, ...

**NOTE**: The `latest` and `latest-full` tags are explicitly set to the latest released version when they are published.

**NOTE**: In the example above, we recommend binding the server to `localhost`, because _Docker_ alters `iptables` and may expose your `tika-server` to the Internet. If you are confident that your `tika-server` is on an isolated network,
you can simply run:

```bash
$ docker run -d -p 9998:9998 apache/tika:<tag>
```

### Custom Config

From version `1.25` and `1.25-full` of the image it is now easier to override the defaults and pass parameters to the running instance.

So, for example, if you wish to disable the _OCR parser_ in the full image you could write a custom configuration:

```bash
cat <<EOT >> tika-config.xml
<?xml version="1.0" encoding="UTF-8"?>
<properties>
  <parsers>
      <parser class="org.apache.tika.parser.DefaultParser">
          <parser-exclude class="org.apache.tika.parser.ocr.TesseractOCRParser"/>
      </parser>
  </parsers>
</properties>
EOT
```

Then, by mounting this custom configuration file as a _Docker_ volume, you could pass the command line parameter to load it:

```bash
$ docker run -d -p 127.0.0.1:9998:9998 -v `pwd`/tika-config.xml:/tika-config.xml apache/tika:2.5.0-full --config /tika-config.xml
```

You can see more configuration examples [here](https://tika.apache.org/2.5.0/configuring.html).

As of version `2.5.0.2`, if you'd like to add extra _jars_ from your local `my-jars` directory to _Tika_'s classpath, mount that directory to `/tika-extras` like so:

```bash
$ docker run -d -p 127.0.0.1:9998:9998 -v `pwd`/my-jars:/tika-extras apache/tika:2.5.0.2-full
```

You may want to do this to add optional components, such as the [`tika-eval`](https://cwiki.apache.org/confluence/display/TIKA/TikaEval) metadata filter, or optional
dependencies such as [**`jai-imageio-jpeg2000`**](https://github.com/jai-imageio/jai-imageio-jpeg2000) (check license compatibility first!).

### Docker Compose Examples

There are a number of sample [_Docker Compose_](https://docs.docker.com/compose/) files included in this repo to allow you to test some different scenarios.

These files use _Docker Compose_ `3.x` series and include:

- `docker-compose-tika-vision.yml`: TensorFlow Inception REST API Vision examples;
- `docker-compose-tika-grobid.yml`: [**Grobid**](https://github.com/grobidOrg/grobid) REST parsing example;
- `docker-compose-tika-customocr.yml`: [**Tesseract OCR**](https://github.com/tesseract-ocr/tesseract) example with custom configuration;
- `docker-compose-tika-ner.yml`: _**Named Entity Recognition**_ example.

The _Docker Compose_ files and configurations (sourced from [`sample-configs`](sample-configs) directory) all have comments in them so you can try different options, or use them as a base to create your own custom configuration.

**N.B.**: You may want to set an environment variable (used in some _Bash_ scripts) matching the version of `tika-docker` you want to work with in the _Docker_ compositions - e.g.

```bash
$ export TAG=1.26
```

Similarly, you should also consult `.env`, which is used in the _Docker Compose_ `.yml` files.

You can install _Docker Compose_ from [here](https://docs.docker.com/compose/install/).

## Building

To build the image from scratch, simply invoke:

```bash
$ docker build -t 'apache/tika' github.com/apache/tika-docker
```

You can then use the following command (using the name you allocated in the `build` command as part of the `-t` option) to run the built container:

```bash
$ docker run -d -p 127.0.0.1:9998:9998 apache/tika
```

## More Information

For more infomation on _Apache Tika Server_, go to the [_Apache Tika Server_ documentation](https://cwiki.apache.org/confluence/display/TIKA/TikaServer).

For more information on _Apache Tika_, go to the official [_Apache Tika_](http://tika.apache.org) project website.

To meet up with others using _Apache Tika_, consider coming to one of the [_Apache Tika_ Virtual Meetups](https://www.meetup.com/apache-tika-community/).

For more information on the _Apache Software Foundation_, go to the [_Apache Software Foundation_](http://apache.org) website.

For a full list of changes as of version `2.5.0.1`, visit [CHANGES](CHANGES.md).

For our current release process, visit [`tika-docker` Release Process](https://cwiki.apache.org/confluence/display/TIKA/Release+Process+for+tika-docker)

## Authors

Apache Tika Dev Team (dev@tika.apache.org)

## Contributors

There have been a range of [contributors](https://github.com/apache/tika-docker/graphs/contributors) on GitHub and via suggestions, including:

- [@grossws](https://github.com/grossws)
- [@arjunyel](https://github.com/arjunyel)
- [@mpdude](https://github.com/mpdude)
- [@laszlocsontosuw](https://github.com/laszlocsontosuw)
- [@tallisonapache](https://github.com/tballison)

## License

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

## Disclaimer

It is worth noting that whilst these Docker images download the binary JARs published by the Apache Tika Team on the Apache Software Foundation distribution sites, only the source release of an Apache Software Foundation project is an official release artefact. See [Release Distribution Policy](https://www.apache.org/dev/release-distribution.html) for more details.

```

```
