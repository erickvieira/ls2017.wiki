## Ferramentas para análise estática de código - 27 de Setembro de 2017  
### Introdução:
 - As ferramentas mostradas a seguir são amplamente usadas pela comunidade para atender às especificações de uma atividade em específico da Engenharia de Software: A Verificação e Validação (V&V);
### Ambientação:  
1. **CheckStyle**: Uma ferramenta voltada para testes iniciais em códigos Java, idealizada principalmente para facilitar a identificação de problemas estruturais do código. No entanto, o analisador se preocupa somente com o atendimento de boas práticas de programação ou ainda quanto ao cumprimento ou não de regras inerentes da linguagem.  
![](https://raw.githubusercontent.com/checkstyle/resources/master/img/checkstyle-logos/checkstyle-logo-260x99.png)  
***  
2. **PMD**: Esta ferramenta se destaca das demais principalmente por conta de dois traços:  
- Ela analisa em tempo real se há pedaços de código sendo duplicados, no momento do _paste_ ("colagem", em português), ou seja, no exato momento em que o usuário/desenvolvedor dá o comando para colar algo na IDE que possua esta ferramenta, ela o avisa de que já há um trecho de código com tais características - auxiliando, assim, a reutilização de código e a modularização do produto de software;
- Seu principal diferencial se dá por não ser exclusiva de Java, mas sim suportando diversas outras linguagens populares, como:
```diff
+ JavaScript
+ C/C++/C#
+ Python
+ XML
```
![](https://pmd.github.io/img/pmd_logo.png)  
***  
3. **SpotBugs**: Uma epécie de sucessor do [FindBugs](https://github.com/findbugsproject/findbugs), uma ferramenta que ficou muito popular na segunda metade da década de 2000, quando a linguagem java começou a atingir seu ápice. Sendo assim, como "herdeiro" do projeto inicial, o SpotBugs veio com mais algumas funcionalidades, mas sem grandes novidades para a versão inicial, que veio logo após a última versão do FindBugs.
![](https://spotbugs.github.io/images/logos/spotbugs_logo_300px.png)  
***  
4. **Find Security Bugs**: Uma ferramenta desenvolvida para facilitar a detecção de bugs que podem causar falhas de segurança no software, como logins não autorizados ou compartilhamento indevido de informações de usuários. Esse tipo de erro, a pesar de consideravelmente comum, é bastante perigoso, ainda mais quando se está inserido em uma realidade com tantas pessoas familiarizada com a tecnologia como a nossa.  
![](https://avatars1.githubusercontent.com/u/16162781?v=4&s=280)  
***  