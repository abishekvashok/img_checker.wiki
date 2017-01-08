# Img_checker

A ruby very simple ruby gem, which can be used to check the dimensions of images on your project.

### Installation

Add it in your Gemfile, or install it using gem.

```gem install img_checker```

### Usage

img_checker require a img_config.yml file in the root of your project which should look like this.
```

- directory: ./hello/**/*.*
  width: 240
  height: 240

- directory: ./helo/**/*.*
  width: 240
  height: 240
```
Then simply run: ```img_checker```
It will list out of files exceeding the size.