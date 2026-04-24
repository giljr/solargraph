# Como configurar o Solargraph

O Solargraph oferece no VS Code:

> Code completion  
> IntelliSense  
> Ir para definicao  
> Hover com documentacao  
> Diagnosticos no editor

## 1) Extensoes no VS Code

Instale a extensao:

```text
Ruby Solargraph (Castwide)
```

Neste projeto, tambem vale conferir se a extensao `Ruby LSP` esta habilitada.
Foi isso que destravou o funcionamento no teste final, junto com `Solargraph: Restart`.

## 2) Gemfile

Garanta que as gems estejam no projeto.

Este template ja inclui:

```ruby
group :development do
  gem "ruby-lsp", require: false
end

group :development, :test do
  gem "solargraph"
end
```

Se ainda nao instalou as dependencias, rode:

```bash
bundle install
```

## 3) Arquivo `.solargraph.yml`

Este projeto ja inclui o arquivo `.solargraph.yml` na raiz com suporte a Rails,
Minitest, RSpec, Capybara, FactoryBot e Devise.

Conteudo atual:

```yaml
# Advanced Solargraph configuration for Rails + RSpec + Minitest + Capybara + FactoryBot + Devise

require:
  - active_record
  - active_support
  - action_controller
  - action_view
  - action_mailer
  - action_cable/engine
  - action_job
  - rspec/core
  - rspec/expectations
  - rspec/mocks
  - rspec/rails
  - minitest/autorun
  - minitest/spec
  - minitest/mock
  - capybara
  - capybara/rspec
  - factory_bot_rails
  - devise
  - devise/test/helpers
  - warden/test/helpers

plugins: []

include:
  - "app/**/*.rb"
  - "app/**/*.erb"
  - "app/**/*.haml"
  - "app/**/*.slim"
  - "app/models/concerns/**/*.rb"
  - "app/controllers/concerns/**/*.rb"
  - "lib/**/*.rb"
  - "spec/**/*.rb"
  - "test/**/*.rb"
  - "lib/tasks/**/*.rake"

exclude:
  - "tmp/**/*"
  - "vendor/**/*"
  - "public/assets/**/*"
  - "node_modules/**/*"
  - "log/**/*"

bundle: true
max_files: 5000

completion: true
diagnostics: true
formatting: true

hover: true
symbols: true
definitions: true
references: true
rename: true
```

## 4) Reiniciar o Solargraph no VS Code

Abra a paleta de comandos:

```text
Ctrl + Shift + P -> Solargraph: Restart
```

Se o Solargraph nao responder como esperado, confira antes se a extensao
`Ruby LSP` esta habilitada no VS Code.

## 5) Atualizar o indice do Solargraph

Rode na raiz do projeto:

```bash
bundle exec solargraph scan
```

Se preferir usar o binstub:

```bash
bin/solargraph scan
```

Depois execute novamente:

```text
Solargraph: Restart
```

## Observacoes importantes

- Rode os comandos na raiz do projeto, onde estao o `Gemfile` e o `.solargraph.yml`.
- Este projeto usa `Minitest` em `test/` e tambem esta preparado para indexar `spec/`.
- O `Gemfile` deste projeto inclui `ruby-lsp` e `solargraph`; no teste que funcionou, o passo final foi habilitar `Ruby LSP` e depois executar `Solargraph: Restart`.
- Se o Solargraph nao encontrar as gems, confira se o VS Code esta usando a mesma versao de Ruby definida no projeto.
- O comando `bundle exec solargraph scan` pode demorar bastante dependendo do ambiente.

## Resultado esperado

Depois disso, o VS Code deve oferecer autocompletar, navegacao para definicoes
e documentacao ao passar o mouse sobre classes e metodos.

## Referencias

- [Solargraph Oficial](https://solargraph.org/)
- [Extensao Ruby Solargraph (Castwide)](https://github.com/castwide/vscode-solargraph)
