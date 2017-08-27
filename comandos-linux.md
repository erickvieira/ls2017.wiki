## Comandos úteis para o console do Linux - 23 de Agosto de 2017
### Exibir o conteúdo de arquivos direto no terminal é fácil, basta digitar `cat arq.txt` (sendo que "arq.txt" pode ser substituído pelo nome do arquivo desejado) e todo o conteúdo do arquivo será exibido logo a baixo do comando, veja:
***
![](http://ap.imagensbrasil.org/images/2017/08/23/DeepinScreenshot_deepin-terminal_20170823210738.png)
***
* No entanto, se for o caso, com o parâmetro `-n` ainda é possível exibir a numeração das linhas; o comando `cat arq.txt -n`, confira:
***
![](http://ap.imagensbrasil.org/images/2017/08/23/DeepinScreenshot_deepin-terminal_20170823212142.png)

### O comando `history` é útil caso se deseje consultar os últimos comandos utilizados no terminal do Linux, pois este comando lista todos na tela, desde o momento em que o sistema foi iniciado pela primeira vez.

### O utilitário `man` é utilizado para ler a documentação de um comando diretamente no terminal, de acordo com o repositório oficial da distribuição. Por exemplo: `git man` exibiria na tela toda a documentação do git disponível pelos desenvolvedores.

### O comando `rsync` pode ser utilizado para a criação de backups de arquivos entre uma máquina e outra ou até mesmo na mesma máquina através de links simbólicos entre pastas. Seu algoritmo se sobressai dos demais disponíveis na comunidade Linux pois este fatora os pacotes em sub pacotes e, através de assinaturas únicas para cada parte do pacote fatorado, consegue descobrir, na outra ponta, quais partes são novas no documento, sendo assim, envia apenas essas, em detrimento das que não sofreram alterações.

### O comando `tail nome_do_arquivo.txt` tem como objetivo demonstrar diferentes versões de um documento de texto, podendo ser muito útil para se destacar novidades em um arquivo de log de erros, por exemplo.