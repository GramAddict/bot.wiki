### Linux/macOS
1. Abra ~/.bash_profile com qualquer editor de texto que você quiser.
2. Inclua a seguinte linha com o caminho completo do diretório do platform-tools: `export PATH=~/Library/Android/sdk/platform-tools/:$PATH`. Esse caminho pode ser diferente dependendo da maneira como você instalou [platform-tools](https://developer.android.com/studio/releases/platform-tools).
3. Salve o arquivo e reinicie o Terminal.

### Windows
1. Na área de trabalho do Windows, clique com o botão direito do mouse em **Meu computador**.
2. No menu pop-up, clique em **Propriedades**.
3. Na janela **Propriedades do sistema**, clique na guia **Avançado** e clique em **Variáveis ​​de ambiente**.
4. Na janela **Variáveis ​​do sistema**, selecione **Path** e clique em **Editar**.
5. Na janela **Editar variáveis ​​do sistema**, insira o cursor no final do campo de valor **Variável**.
6. Se o último caractere não for um ponto-e-vírgula (;), adicione um.
7. Após o ponto e vírgula final, digite o caminho completo para o diretório do platform-tools: `C:\Users\USERNAME\AppData\Local\Android\sdk\platform-tools`. Esse caminho pode ser diferente dependendo da maneira como você instalou [platform-tools](https://developer.android.com/studio/releases/platform-tools).
8. Clique em **OK** em cada janela aberta e reinicie o prompt de comando.

OBS: Em alguns casos no passo 5 você deve clicar em **Novo** e inserir o caminho completo para o diretório do platform-tools **(passo 7)** e seguir o **passo 8**.