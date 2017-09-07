## Ferramentas do Cloud Native Landscape Project - 30 de Agosto de 2017  
![](https://raw.githubusercontent.com/cncf/landscape/master/landscape/CloudNativeLandscape_v0.9.6.jpg)  
   _Fonte da imagem: https://github.com/cncf/landscape_
***
### Produtos reconhecidos/produtos na figura: 3/264  
* **MySQL**  
* **PostgreSQL**  
* **GitHub**  
***
### Produtos Pessoalmente Interessantes  
1. **MariaDB**: Um Banco de Dados, surgido a partir de um _fork_ do MySQL, cujo criador é o mesmo do próprio MySQL ([Michael 'Monty' Widenius](https://pt.wikipedia.org/wiki/Michael_Widenius)). O objetivo inicial do projeto era ser uma cópia fiel do produto original, mas sob licença GLP v2. Os usuários (desenvolvedores) geralmente buscam o MariaDB por conta de seus pacotes adicionais de segurança, que são perceptivelmente mais robustos que os originais; todas as versões do MariaDB são lançadas já com os pacotes herdados do MySQL adjunto às melhorias implementadas pelos desenvolvedores.  
2. **Bitbucket**: Um sistema gerenciador de repositórios que, diferentemente do GitHub mescla influências tanto do próprio Git quanto do Mercurial (que é um sistema de controle de versão distribuído). Além do sistema de controle de versão próprio, o Bitbucket suporta ainda retrocompatibilidade com o sistema padrão do Git. Além disso, o projeto foi majoritariamente escrito utilizando Python.  
3. **Amazon Web Services**: Um pacote de serviços baseados em núvens provido pela Amazon. Os principais serviços fornecidos são gerenciadores de arquivos em nuvem, que podem variar de acordo com a necessidade do usuário; sendo o Amazon S3 o mais comum e amplamente adotado pela maioria dos usuários que carecem de algum serviço do tipo - neste plano o usuário escolhe um limite de armazenamento e paga de acordo com sua escolha; já o Amazon EC2 (Elastic Computer Cloud) é mais indicado para usuários que não têm total conhecimento do quanto de espaço precisarão para armazenar seus arquivos, sendo assim, o serviço fornece um limite expansível e [virtualmente infinito](https://www.oeduardomoreira.com.br/cidadao-envia-2-petabytes-de-pornografia-para-testar-plano-ilimitado-de-armazenamento-na-nuvem-da-amazon/).  
4. **Firebase**: Um pacote de serviços da Google, idealizado para ser um facilitador entre o desenvolvedor e a necessidade de um Banco de Dados, comumente encontrado em todo tipo de aplicação web. Criado sob a premissa de encurtar a relação entre desenvolvedor e usuário, fazendo com que o este (desenvolvedor) possa dar mais atenção às necessidades de seus usuários, já que não tem mais que se preocupar tanto com a infraestrutura de seu software, pois há ferramentas no Firebase voltadas para modelagem de dados instantânea (entidades do código podem ser facilmente traduzidas em tabelas para BD, por exemplo) e sem a necessidade de comandos elaborados e minuciosos.  
5. **Docker**: Um pacote de serviços desenvolvidos em [Go](https://pt.wikipedia.org/wiki/Go_(linguagem_de_programação)) (uma linguagem de alto desempenho desenvolvida pela Google e com influências claras de C, Java dentre outras linguagens de programação modernas). Seu intuíto é ser um padronizador de ambiente de desenvolvimento; valendo-se do conceito de "conteiner", o software provém pequenos acotes de serviços virtualizados que interagem diretamente com o kernel comum do sistema operacional e suas bibliotecas - ou seja, ele não virtualiza o sistema operacional todo mas sim as partes convenientes ao projeto para o qual fora designado. É uma ferramenta importante para desenvolvimento em equipe, pois garante aos desenvolvedores que haja concordância entre as configurações de suas máquinas, mesmo que utilizem sistemas operacionais e ambientes de desenvolvimento distintos.  
6. **TeamCity**: Uma ferramenta desenvolvida para dar atenção ao [Modelo de Desenvolvimento de Software Orientado a Testes](http://www.devmedia.com.br/tdd-fundamentos-do-desenvolvimento-orientado-a-testes/28151), onde é possível armazenar rotinas de testes ou até mesmo testes individuais e simples para partes do código. É principalmente empregado para a integração contínua de pedaços de código em _Java_; ideal para ambientes onde a modificação do código ocorre frequentemente e é necessário garantir que o que está sendo construído não afete negativamente o que já está pronto.  
7. **Vault**: Uma ferramenta que permite armazenar, de maneira segura, senhas e chaves de usuários que utilizem os softwares aos quais está vinculada. Basicamente, a ferramenta faz tanto o papel de um "cofre" para armazenar os segredos do software, como também uma espécie de segurança privado que controla o acesso à essas informações por parte de terceiros.  
8. **Google Cloud**: Um pacote de serviços oferecidos pela Google sob a justificativa de dar ao desenvolvedor mais conforto para a execução de seus projetos, já que não é mais necessário se preocupar com infraestrutura de rede, como por exemplo, escalabilidade de servidores. Os serviços abrangem desde personalização de máquinas para atendimento das demandas e dentro do orçamento da empresa à até mesmo aprendizagem de máquina, empregada para que as aplicações hospedadas possam usufrir do poder da inteligência artificial desenvolvida pela empresa, especializada em reconhecimento de imagens. Além disso, é importante destacar uma ferramenta em especial: o StackDriver, um gerenciador de arquivos que permite ao usuário ter acesso tanto a seus dados do Cloud Platform quanto do AWS da Amazon, ou seja, não priva o usuário do poder de escolha, auxiliando-o na manutenção de ambos por um único painel.  
9. **Loggly**: Um gerenciador de logs de erros que permite ao usuário concentrar informações de logs de micro serviços espalhados em vários servidores de maneira fácil e rápida. Basicamente, todas as informações são dispostas no painel e podem ser filtradas de acordo com as especificidades de cada serviço.  
10. **Ubuntu Cloud Computing**: Um sistema de armazenamento e gerenciamento de arquivos em núvem provido pela Canonical, mesma mantenedora do sistema operacional Ubuntu e de diversos outros projetos de código aberto. Atualmente o UCC conta com serviços padronizados para rodar em conformidade com os serviços da Amazon: Amazon S3 e Amazon EC2. Recentemente, a Canonical anunciou uma parceria com os desenvolvedores do OpenStack, gerando inclusive uma versão híbrida de seus sistemas, voltada para alto desempenho das máquinas.  
***
### Divisão e Escolha
* **App Definition & Development**:
    * **Database & Data Warehouse**: ................................. _MariaDB_
    * **Streaming**: ................................................ _DataFlow_
    * **SCM**: ........................................................ _GitHub_
    * **Registery Devices**: ................................ _Google Registery_
    * **Application Definition**: .................................... _Bitnami_
* **Orchestration & Management**:
    * **Scheduling & Orchestration**: .................................. _Nomad_
    * **Cordination & Service Discovery**: ............................ _Consul_
    * **Service Management**: ...................................... _WeaveFlux_
* **Runtime**:
    * **Cloud-Native Storage**: ...................................... _REX-Ray_
    * **Container Runtime**: ..................................... _Container d_
    * **Cloud-Native Network**: .......................................... _CNI_
* **Povisioning**:
    * **Bare Metal**: ................................................... _Maas_
    * **Infr. Automation**: ............................................. _Juju_
    * **Host Management / Tooling**: ............................... _SaltStack_
    * **CI / CD**: .................................................... _Travis_
    * **CI / CD Security**: ............................................ _Vault_
* **Public Cloud**:
    * **Clouds**: ...................................... _Google Cloud Platform_
* **Platform**:
    * **PaSS / Container Service**: ................................... _Docker_
    * **Serverless / Event-based**: ................................. _Firebase_
* **Observability & Analiysis**:
    * **Monitoring**: ............................................. _StakDriver_
    * **Logging**: .................................................... _Loggly_
    * **Tracing**: .................................................... _Jaeger_
***
### Justificativas e Considerações Finais  
É evidente que essas ferramentas são muito importantes em suas respectivas áreas. No entanto, as tendências atuais apontam para um futuro em que o mercado preze mais por desenvolvedores especializados em áreas específicas do que programadores _completos_, que, embora conheçam **N** linguagens de programação e **N³** ferramentas, não são efetivamente produtivos nem em **1/10 N** delas. Tendo isso em vista e tomando como foco para a minha carreira profissional, não vejo porque me preocupar tanto em conhecer uma infinidade de áreas e suas respectivas ferramentas; já que é mais saudável eleger algumas e se concentrar em ser bom nelas.  
No entanto, também é evidente que nem todas essas áreas compõem ou são compostas por atividades decisivas do desenvolvimento de software, muito pelo contrário, várias delas são apenas _áreas de apoio_, que servem apenas para dar suporte ou desempenhar papeis muito pontuais no desenvolvimento, como é o caso do Git. Esse não é o foco do argumento supracitado, é de se reconhecer a necessidade dessas áreas de apoio. Contudo, vale esclarecer então o que exatamente é proposto:  
Primeiramente, vale destrinchar a informação da imagem. É possível ver que há ferramentas de vários nichos de desenvolvimento, algumas até muito específicas para uma finalidade que não é tão comum no dia a dia do programador convencional (o programador que lida com demandas comuns de mercado). Ou seja, essas ferramentas já são desenvolvidas pensando em atender a necessidades específicas de grupos específicos. Então, a crítica aqui é quanto à suposta necessidade de ser um _expert_ na maioria delas, pois isso provavelmente é surreal até para desenvolvedores que atuam há anos no mercado.
Pois bem, para concluir, ressalto aqui três ferramentas que me saltaram muito aos olhos quando pesquisei mais a respeito (daquelas citadas acima):
* **MariaDB**: por ser um banco de dados baseado no MySQL, mas com patches de segurança incrementais, o que dá mais credibilidade ao projeto (sem citar o fato de ser open source);
* **Docker**: a possibilidade de padronizar um ambiente de trabalho sem muito esforço ou virtualização de máquinas (propriamente ditas) inteiras, apenas para fins de conformidade, é muito animadora e espero poder utilizar essa nova ferramenta do meu "arsenal" em breve;
* **Firebase**: outra ferramenta muito excitante, juntamente pelo fato de eliminar a necessidade de um modelo prévio de base de dados já é uma "mão na roda" na hora de fazer um protótipo, por exemplo.