# Danicic Karadzic Cyrillic Bible API

## About

This Bible API leverages JSON for simple chapter fetching. Books are split into its own folders which contain each chapter in JSON format named as a chapter number.

## Using Bible API

You don't need API key or similar authentication to use this API. It works out of the box. All you have to do is make a request to a following endpoint:

```
  https://cdn.jsdelivr.net/gh/dejanpls/biblija@$main/books/{book}/{chapter}.json`;

  {book} => Desired Bible Book (e.g. Genesis)
  {chapter} => Desired chapter number (e.g. 1.json)
```

## Licence

Bible API is licensed under MIT license
