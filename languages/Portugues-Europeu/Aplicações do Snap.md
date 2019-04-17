Infelizmente, as aplicações do Snap quase não são compatíveis com todos os temas de ícones, porque os caminhos de ícones das aplicações instaladas via Snap são rigidamente codificados e seus ficheiros `.desktop` não estão hospedados no directório `~/.local/share/applications` e `/usr/share/applications`.

Para resolvê-lo, por favor, siga as instruções:

1. Faça:

```bash
# Copie todos os ficheiros .desktop de todas as aplicações para "~/.local/share/applications"
sudo cp /var/lib/snapd/desktop/applications/*.desktop ~/.local/share/applications
# Para tornar os ficheiros acessíveis publicamente
sudo chmod -R 777 ~/.local/share/applications
# Para remover as duplicações
sudo rm /var/lib/snapd/desktop/applications/*.desktop
```

2. Vá ao directório `~/.local/share/applications`;
3. Abra cada ficheiro `.desktop` da aplicação do Snap com o seu editor de texto favorito e substitua o caminho rigidamente codificado do `Icon=` pelo caminho simples sem extensão. Por exemplo, se você utilizar Insomnia:

```bash
# Substitua...
Icon=snap/icons/icon.png
# por
Icon=insomnia
```

4. Execute o comando `update-desktop-database` no terminal para actualizar a lista de aplicações.
