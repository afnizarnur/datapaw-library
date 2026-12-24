<div align="center">
  <img src=".github/icon.svg" width="64" alt="">
  <h1>Datapaw Library</h1>
  <p>Ready-to-use data for the Datapaw Figma plugin, added by the community.</p>
  <p><a href="https://www.figma.com/community/plugin/1434312636542908147/datapaw-google-sheets-json-string-currency-number-fake-data-and-more">Datapaw on Figma</a> · <a href="docs/contributing.md">Add your data</a> · <a href="https://github.com/afnizarnur/datapaw-library/issues">Issues</a></p>
</div>

https://github.com/user-attachments/assets/468d8445-af79-426a-9a6d-61340db47a60

## Install

There is nothing to install here. Get [Datapaw on Figma Community](https://www.figma.com/community/plugin/1434312636542908147/datapaw-google-sheets-json-string-currency-number-fake-data-and-more), and the library comes with it.

## Use

Open Datapaw, go to the Library tab, pick a set and use it in your design. The library has:

- Text, numbers, dates and times
- Several variables in one set
- JSON, Google Sheets and APIs
- Images

## Add your data

Anyone can add a set. Put a JSON file in the right folder under `data`, then open a pull request:

```json
{
  "name": "Button Labels",
  "description": "A collection of common button labels and call-to-action text",
  "datatype": "string",
  "isFeatured": false,
  "data": {
    "textItems": ["Get Started", "Learn More", "Sign Up Now"],
    "orderType": "Random",
    "prefix": "",
    "suffix": ""
  },
  "tags": ["buttons", "cta", "ui"]
}
```

Keep it realistic, safe and free of copyrighted content. The checklist and an example of every type are in [Add data to the library](docs/contributing.md).

## Develop

`index.json` is the list the plugin reads. It is built again on its own when data lands on `main`, or by hand:

```bash
npm install
node scripts/generate-index.js
```

## License

[MIT](LICENSE) © [Afnizar Nur Ghifari](https://afnizarnur.com)
