Sistema Web Java de Postagens

Este projeto consiste em uma aplicação web desenvolvida como parte dos estudos de desenvolvimento de software no Instituto Federal Catarinense (IFC) — Campus Videira, sob a autoria de Sofia de Mello. A proposta central foi construir um sistema completo para apresentação de portfólio, catálogo visual e publicação de resenhas e artigos, adotando o padrão de arquitetura Model-View-Controller (MVC) sobre a plataforma Java.

A aplicação integra a camada de apresentação em JSP e Bootstrap com regras de negócio em Servlets e persistência relacional com o MySQL. Todo o controle de dependências e automação de build é gerenciado através do Apache Maven.


1. Arquitetura e Organização do Sistema

O sistema está estruturado de acordo com as responsabilidades clássicas do padrão MVC:

Na camada Model, encontram-se as classes que representam as entidades de negócio do domínio da aplicação, como Usuario, Projeto e Postagem, contendo seus atributos, construtores e métodos de acesso (getters e setters).

A camada Controller é composta por Servlets Java (anotadas com @WebServlet), responsáveis por interceptar as requisições HTTP enviadas pelo navegador, validar parâmetros recebidos de formulários, invocar as operações correspondentes na camada de acesso a dados e despachar o usuário para a visão JSP adequada. Essa camada gerencia o ciclo de autenticação, o controle de sessão HTTP e o fluxo das operações de CRUD para projetos e postagens.

Na camada de persistência (Data Access Object - DAO), as classes UsuarioDAO, CadastroProjetos e PostagemDAO concentram a execução de comandos SQL via JDBC. A classe ConexaoDB centraliza a abertura e o fechamento de conexões com o banco MySQL, utilizando o driver oficial MySQL Connector/J.

A camada View foi construída com páginas JSP combinadas com a biblioteca de tags JSTL. A interface conta com um tema visual personalizado em modo escuro, tipografia com fontes integradas, layout responsivo baseado em Bootstrap 5 e componentes visuais para exibição de cartazes e mídias no catálogo.


2. Segurança e Controle de Acesso

O controle de acesso autentica os usuários por meio de e-mail e senha. Para garantir a segurança das credenciais no banco de dados, o sistema adota a biblioteca jBCrypt, gerando hashes criptográficos unidirecionais com salt para as senhas antes do armazenamento. 

Durante a navegação, o estado de login do usuário é mantido em sessão pelo servidor através de HttpSession, permitindo que apenas sessões ativas tenham acesso às funções restritas de criação, edição e exclusão de conteúdos.


3. Estrutura de Diretórios

A organização física dos arquivos segue a convenção padrão do Maven para projetos web:

- src/main/java/controller: Servlets responsáveis pelo mapeamento de rotas e despacho de requisições.
- src/main/java/dao: Classes de acesso a dados com consultas e comandos SQL via JDBC.
- src/main/java/model: Entidades que modelam os dados de usuários, projetos e publicações.
- src/main/webapp/assets: Arquivos estáticos do front-end, incluindo folhas de estilo (estilos.css e Bootstrap), scripts JavaScript (jQuery e complementos) e imagens locais.
- src/main/webapp/WEB-INF: Arquivos de configuração de implantação (web.xml) e páginas tratadas para erros de rota (404 e 500).
- src/main/webapp: Arquivos JSP que compõem as telas da aplicação.
- pom.xml: Arquivo de configuração de dependências e plugins de build do Apache Maven.
- portfolio.sql: Script de banco de dados com a criação da estrutura de tabelas.


4. Ambiente e Pré-requisitos

Para executar e depurar a aplicação em ambiente local de desenvolvimento, são necessários:

- Java Development Kit (JDK) na versão 23 instalada e configurada nas variáveis de ambiente do sistema.
- Eclipse IDE for Enterprise Java and Web Developers, que fornece suporte nativo a ferramentas web, servidores de aplicação e integração com Maven.
- Apache Tomcat 11.0 descompactado em diretório local da máquina.
- Servidor MySQL em execução, podendo ser utilizado através do painel do XAMPP ou instalação independente do MySQL Server.


5. Passo a Passo para Configuração e Execução

Preparação do Banco de Dados:
Antes de iniciar o servidor web, é necessário inicializar o serviço do MySQL no painel de controle do XAMPP ou por linha de comando. Acesse o gerenciador de banco de sua preferência (como o phpMyAdmin) e execute integralmente as instruções contidas no arquivo portfolio.sql, presente na raiz do repositório. Este procedimento cria a base de dados e as tabelas com os devidos relacionamentos e chaves primárias. Caso seu ambiente MySQL local utilize usuário ou senha diferentes do padrão (usuário root e sem senha), ajuste essas informações na classe ConexaoDB localizada no pacote dao.

Importação do Projeto no Eclipse:
Com o Eclipse aberto, selecione o menu File, clique em Import e escolha a opção Existing Maven Projects dentro da categoria Maven. Aponte para a pasta raiz onde o repositório foi clonado e conclua o assistente. O Eclipse baixará automaticamente as dependências declaradas no pom.xml. Caso apareça alguma pendência de compilação, clique com o botão direito no projeto, acesse Maven e execute a opção Update Project marcando a caixa de seleção Force Update of Snapshots/Releases.

Vinculação do Servidor Tomcat e Execução:
Para associar o servidor ao projeto, acesse Window > Preferences > Server > Runtime Environments, adicione o Apache Tomcat v11.0 e informe o caminho da pasta onde o Tomcat está instalado na sua máquina. Em seguida, acerte as propriedades do projeto em Targeted Runtimes marcando o Apache Tomcat 11 como servidor de execução.

Para colocar o projeto no ar, clique com o botão direito sobre o projeto no explorador do Eclipse, escolha Run As e selecione Run on Server. Após a conclusão da inicialização do Tomcat exibida no console, a aplicação estará pronta para uso no navegador pelo endereço base:
http://localhost:8080/Portfolio/


6. Autoria

Projeto desenvolvido por Sofia de Mello no Instituto Federal Catarinense (IFC) — Campus Videira.
