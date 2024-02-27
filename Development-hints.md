### YAML compilation

The grammar itself is defined in YAML files. They need to be [converted to JSON](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide#developing-a-new-grammar-extension) before VS Code can work with them. First, install the conversion tool as a dev dependency:

```bash
npm install js-yaml --save-dev
```

Then:

```bash
npx js-yaml syntaxes/slim.tmLanguage.yaml > syntaxes/slim.tmLanguage.json
npx js-yaml syntaxes/interpolated-ruby.yaml > syntaxes/interpolated-ruby.json
```

### Tests

Unit tests are in `tests/unit_tests.slim`. 

Install the [vscode-tmgrammar-test](https://github.com/PanAeon/vscode-tmgrammar-test) tool.

Run tests and inspect the `results.txt` file:

```sh
npx vscode-tmgrammar-test \
    -g syntaxes/slim.tmLanguage.json \
    -g tests/support_grammars/html.tmLanguage.json \
    -g tests/support_grammars/ruby.cson.json \
    -g tests/support_grammars/coffeescript.tmLanguage.json \
    -g tests/support_grammars/css.tmLanguage.json \
    -g tests/support_grammars/less.tmLanguage.json \
    -g tests/support_grammars/erb.cson.json \
    -g tests/support_grammars/JavaScript.tmLanguage.json \
    -g tests/support_grammars/markdown.tmLanguage.json \
    -g tests/support_grammars/scss.tmLanguage.json \
    -g tests/support_grammars/sass.tmLanguage.json \
    -g tests/support_grammars/html-derivative.tmLanguage.json \
    tests/unit_tests.slim > results.txt
```

The support grammars for Ruby and ERB were taken from the [vscode-ruby-lsp](https://github.com/Shopify/vscode-ruby-lsp/tree/main/grammars) project. The other ones from various other sources.

There is also the [`tests/test_suite.slim`](https://github.com/borama/vscode-ruby-slim/blob/main/tests/test_suite.slim) file that can be opened and inspected visually. It has been extracted from the [Literate tests](https://github.com/slim-template/slim/blob/main/test/literate/TESTS.md) in the Slim repository.

### Slim output test

Useful to find out whether some syntax is supported by Slim itself.

```bash
echo "markdown:
  <br aa=\"#{bb}\">" | slimrb -s -l '{ bb: "something" }'

```

### Pack extension

```bash
npx vsce package
```

### Changelog tips

See [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

