* `alternative-icon.sh` – permite que você modifiques o ícone alternativo;
* `build_color_folders.sh` – gera novas cores de directórios;
* `build_gradient_folders.sh` – substitui o gradiente de directórios:
  * O directório padrão é `folder-discodingo`;
  * Lembre-se de copiar o directório `discodingo` do directório` folders` neste repositório para um novo directório seguro. Dentro do directório seguro, você pode substituir as cores do gradiente;
  * Depois disto, utilize o KRename para renomear o `discodingo` com seu novo nome. Alguns ícones serão quebrados, mas você pode corrigi-los, utilizando o comando no terminal: `rename -s 'discodingo' -- 'seu_novo_nome' * .svg`;
* `ffsvg.sh PATH...` – localiza, corrige e limpa ficheiros SVG;
* `_clean_attrs.sed` – remove atributos não utilizados atributos com valores padrão de elementos dentro de ficheiro SVG (parte de `ffsvg.sh`)
* `_clean_style_attr.sed` – remove propriedades não usadas e propriedades com valores padrão de atributos de estilo dentro de ficheiros SVG (parte de `ffsvg.sh`);
* `_fix_color_scheme.sh FILE...` – procura nos ficheiros SVG as determinadas cores e substitui-as pela classe de folha de estilo correspondente. Corrige um esquema de cores após o Inkscape (parte do `ffsvg.sh`);
* `_scour.sh FILE...` – classe *wrapper* Scour (parte de `ffsvg.sh`);
* `_svgo.yml` – configuração do [SVGO](https://github.com/svg/svgo) (parte de `ffsvg.sh`).

**Observe que o SVG0 é mais recomendado do que o Scour. Você deve instalar o SVGO via `npm` antes.**

## _Snippets_ úteis

Otimiza e corrige ficheiros SVG adicionados ou modificados, mas não enviados para o repositório (recomendado)

```
git status --porcelain | awk '/A|M/{print $2}' | xargs ./tools/ffsvg.sh
```
