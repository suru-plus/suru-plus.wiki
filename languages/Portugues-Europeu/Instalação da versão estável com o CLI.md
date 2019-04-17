Utilize os _scripts_ para instalar a versão mais recente directamente deste repositório (independentemente da sua distribuição):

**OBSERVAÇÃO:** Utilize o mesmo comando para atualizar o tema do ícone.

## Directório `root` (recomendado)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | sh
```

## Directório pessoal para GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="$HOME/.icons" sh
```

## Directório pessoal para KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="$HOME/.local/share/icons" sh
```

## Sistemas \*BSD

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env DESTDIR="/usr/local/share/icons" sh
```

## Desintalação

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | env uninstall=true sh
```
