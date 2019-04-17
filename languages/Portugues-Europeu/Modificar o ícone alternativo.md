- [Firefox](#firefox)
- [Ícone alternativo](#%C3%ADcone-alternativo)
- [Ícone de gestor de arquivos](#%C3%ADcone-de-gestor-de-ficheiros)

### Firefox

1. Vá ao directório `/usr/share/applications/`;
2. Vá ao ficheiro `.desktop` do Firefox;
3. Abra o ficheiro com o seu editor de texto favorito;
4. Encontre a opção `Icon=` e substitua-a por uma das três alternativas: `Icon=firefox` ou `Icon=firefox-mozilla` ou `Icon=firefox-traditional`. Guarde o ficheiro.

### Ícone alternativo

1. Abra o terminal e execute `cd ~/Suru++/apps/scalable/`;
2. Dentro deste directório, transfira e guarde o _script_ no terminal:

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

	Se você não gosta dum alternativo e quer tentar outro, execute assim:

	```bash
	=> Velho link simbólico
	user-alt1.svg
	=> Novo link simbólico
	user-alt2.svg
	```

### Ícone de gestor de ficheiros

1. Vá ao directório `/usr/share/applications`, por exemplo, se você quiser mudar o ícone padrão do Nautilus, seu gestor de arquivos ficheiros, encontre o ficheiro `nautilus.desktop`
2. Execute como `sudo` e mude `Icon=` para quaisquer destes:

 * `Icon=file-manager`
 * `Icon=caja`
 * `Icon=nautilus`
 * `Icon=nemo`
 * `Icon=spacefm-find`
 * `Icon=thunar`

Lembre-se de que, se você instalar uma nova actualização do seu sistema, os ficheiros `.desktop` serão revertidos para o nome do ícone original. Mova-os para `~./local/share/applications`. Note ainda que após a actualização do seu sistema, ele irá adicionar automaticamente os ficheiros `.desktop` em `/usr/share/applications`, então você precisa removê-los novamente.
