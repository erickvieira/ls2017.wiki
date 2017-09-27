## Ferramentas para análise estática de código - 27 de Setembro de 2017  
### Ambientação:  
1. **CheckStyle**: Uma ferramenta voltada para testes iniciais em códigos Java, idealizada principalmente para facilitar a identificação de problemas estruturais do código. No entanto, o analisador se preocupa somente com o atendimento de boas práticas de programação ou ainda quanto ao cumprimento ou não de regras inerentes da linguagem.  
![](https://raw.githubusercontent.com/checkstyle/resources/master/img/checkstyle-logos/checkstyle-logo-260x99.png)  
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
3. **SpotBugs**:  
![](https://spotbugs.github.io/images/logos/spotbugs_logo_300px.png)