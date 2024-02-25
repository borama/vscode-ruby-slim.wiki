### YAML compilation

```bash
npx js-yaml syntaxes/slim.tmLanguage.yaml > syntaxes/slim.tmLanguage.json
npx js-yaml syntaxes/interpolated-ruby.yaml > syntaxes/interpolated-ruby.json
```

### Tests run

See the [vscode-tmgrammar-test](https://github.com/PanAeon/vscode-tmgrammar-test) project.

```sh
npx vscode-tmgrammar-test \
    -g syntaxes/slim.tmLanguage.json \
    -g tests/support_grammars/html.tmLanguage.json \
    -g tests/support_grammars/ruby.tmLanguage.json \
    -g tests/support_grammars/coffeescript.tmLanguage.json \
    -g tests/support_grammars/css.tmLanguage.json \
    -g tests/support_grammars/less.tmLanguage.json \
    -g tests/support_grammars/erb.tmLanguage.json \
    -g tests/support_grammars/JavaScript.tmLanguage.json \
    -g tests/support_grammars/markdown.tmLanguage.json \
    -g tests/support_grammars/scss.tmLanguage.json \
    -g tests/support_grammars/sass.tmLanguage.json \
    -g tests/support_grammars/html-derivative.tmLanguage.json \
    tests/syntax_test_slim.slim > results.txt
```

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

