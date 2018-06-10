# File info view helper

The `File info view helper` allows to print a small information snippet for files given it's path. The information includes a friendly icon (requires FontAwesome for now) that indicates the file type and its size, with units varying from `Bytes (B)` to `Yottabytes (YB)`.

Currently supports 25+ different extensions on 10 different categories, ex:. the `archive` category includes extensions like `7z`, `gz`, `tar` or `zip` while the `code` category includes extensions like `html`, `js` or `php`.

## Installation

Follow the instructions on [FontAwesome's get started page](https://fontawesome.com/get-started) and choose your preferred method to install FontAwesome in your Zend Framework application.

## Configuration

At this point, no additional configuration is needed.

## Usage

The `File info view helper` provides three arguments:
* filePath - **mandatory**;
* absolute - optional, defaults to `false`, set to `true` to use absolute file paths;
* style - optional, defaults to `far`, FontAwesome's regular style. Allows to define FontAwesome's solid style using `fas`.

In any view, call the `File info view helper` providing a valid file path relative to your `public` application folder:

`$this->fileInfo('somefile.txt');`

If you want to use a file outside the `public` application folder, just use the absolute path and set the 2nd argument to `true`:

`$this->fileInfo('/tmp/somefile.txt', true);`

If you want to use FontAwesome's solid style call:

`$this->fileInfo('somefile.txt.', false, 'fas');`

## Demo

Example of file info with **regular** FontAwesome style:

![File info view helper demo with regular styles](https://raw.githubusercontent.com/wiki/rolandoisidoro/zf-utils/img/file-info/file-info-far.png)

Example of file info with **solid** FontAwesome style:

![File info view helper demo with solid styles](https://raw.githubusercontent.com/wiki/rolandoisidoro/zf-utils/img/file-info/file-info-fas.png)