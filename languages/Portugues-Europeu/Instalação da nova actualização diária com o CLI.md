Você receberá diariamente ou semanalmente os últimos _commits_ directamente deste repositório (independentemente da sua distribuição). É importante observar que a versão beta/instável pode ter alguma instabilidade, erros técnicos e algo quebrado.

**OBSERVAÇÃO:** Utilize o mesmo comando para actualizar o tema do ícone.

## Directório `root` (recomendado)

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta sh
```

## Directório pessoal para GTK

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.icons" sh
```

## Directório pessoal para KDE

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="$HOME/.local/share/icons" sh
```

## Sistemas \*BSD

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env DESTDIR="/usr/local/share/icons" sh
```

## Desintalação

```
wget -qO- https://raw.githubusercontent.com/suru-plus/suru-plus/master/install.sh | TAG=beta env uninstall=true sh
```
