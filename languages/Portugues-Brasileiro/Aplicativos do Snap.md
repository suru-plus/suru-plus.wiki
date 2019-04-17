Infelizmente, os aplicativos do Snap quase não são compatíveis com todos os temas de ícones, porque os caminhos de ícones dos aplicativos instalados via Snap são rigidamente codificados e seus arquivos `.desktop` não estão hospedados na pasta `~/.local/share/applications` e `/usr/share/applications`.

Para resolvê-lo, por favor, siga as instruções:

1. Faça:

```bash
# Copie todos os arquivos .desktop de todos os aplicativos para "~/.local/share/applications"
sudo cp /var/lib/snapd/desktop/applications/*.desktop ~/.local/share/applications
# Para tornar os arquivos acessíveis publicamente
sudo chmod -R 777 ~/.local/share/applications
# Para remover as duplicatas
sudo rm /var/lib/snapd/desktop/applications/*.desktop
```

2. Vá à pasta `~/.local/share/applications`;
3. Abra cada arquivo `.desktop` do aplicativo Snap com o seu editor de texto favorito e substitua o caminho rigidamente codificado do `Icon=` para o caminho simples sem extensão. Por exemplo, se você usar Insomnia:

```bash
# Substitua...
Icon=snap/icons/icon.png
# por
Icon=insomnia
```

4. Execute o comando `update-desktop-database` no terminal para atualizar a lista de aplicativos.
