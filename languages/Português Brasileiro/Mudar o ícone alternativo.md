- [Firefox](#firefox)
- [Ícone alternativo](#%C3%ADcone-alternativo)
- [Ícone de gerenciador de arquivos](#%C3%ADcone-de-gerenciador-de-arquivos)

### Firefox

1. Vá à pasta `/usr/share/applications/`;
2. Vá ao arquivo `.desktop` do Firefox;
3. Abra o arquivo com o seu editor de texto favorito;
4. Ache a opção `Icon=` e substitua-a por uma das três alternativas: `Icon=firefox` ou `Icon=firefox-mozilla` ou `Icon=firefox-traditional`. Salve o arquivo.

### Ícone alternativo

1. Abra o terminal e execute `cd ~/Suru++/apps/scalable/`;
2. Dentro desta pasta, baixe e salve o _script_ no terminal:

   ```
   wget https://raw.githubusercontent.com/suru-plus/suru-plus/master/tools/alternative-icon.sh
   ```

3. Torne-o executável e confiável:

   ```
   chmod a+x alternative-icon.sh
   ```

4. Execute o _script_:

   ```
   ./alternative-icon.sh
   ```

   Você será perguntado, por exemplo:


	```bash
	~/alt-icon.sh
	=> Velho link simbólico
	user.svg
	=> Novo link simbólico
	user-alt1.svg
	```

	Se você não gosta de um alternativo e quer tentar outro, execute assim:

	```bash
	=> Velho link simbólico
	user-alt1.svg
	=> Novo link simbólico
	user-alt2.svg
	```

### Ícone de gerenciador de arquivos

1. Vá à pasta `/usr/share/applications`, por exemplo, se você quiser mudar o ícone padrão do Nautilus, seu gerenciador de arquivos favoritos, ache o arquivo `nautilus.desktop`
2. Execute como `sudo` e mude `Icon=` para quaisquer desses:

 * `Icon=file-manager`
 * `Icon=caja`
 * `Icon=nautilus`
 * `Icon=nemo`
 * `Icon=spacefm-find`
 * `Icon=thunar`

Lembre-se de que, se você instalar uma nova atualização do seu sistema, esses arquivos `.desktop` serão revertidos para o nome do ícone original. Mova-os para `~./local/share/applications`. Note que após a atualização do seu sistema, ele irá adicionar automaticamente os arquivos `.desktop` em `/usr/share/applications`, então você precisa removê-los novamente.
