# krea-downloader

A shell script to download asset files from the Krea API to a local directory on macOS. Uses a SQLite database to keep track of downloaded files, so that it only downloads a file once.

## Installation

1. Copy the `krea-downloader` executable to `/usr/local/bin`, or any other directory in PATH.
2. Create the configuration file `~/.config/krea-downloader`.

The configuration file is a shell script which must define two enviroment variables:

- `KREA_TOKEN` a Krea API token for the user you want to download the files of;
- `DIRECTORY` the path to the directory on your Mac where krea-downloader will keep its database and where it will download files to.

## Usage

Run `krea-downloader` from the terminal and it will query the Krea API to make a list of all your Krea assets. Afterwards it will download up to 1000 files it hasn't downloaded before.
If you are trying to download more than 1000 files, rerun `krea-downloader` as often as needed.
