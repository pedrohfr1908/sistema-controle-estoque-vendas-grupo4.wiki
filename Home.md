SISTEMA DE CONTROLE DE ESTOQUE E VENDAS — DOCUMENTAÇÃO OFICIAL (WIKI)

1. INTRODUÇÃO

O que é o sistema e o que ele faz?
O Sistema de Controle de Estoque e Vendas é uma aplicação web completa, desenvolvida em arquitetura cliente-servidor desacoplada, projetada para modernizar e automatizar a rotina operacional de estabelecimentos comerciais de pequeno e médio porte (como mercearias, lojas de conveniência, papelarias e varejos locais).

O software centraliza todo o ciclo comercial da loja em uma única interface web responsiva, permitindo:
- Gestão de Cadastros Base: Organização de produtos por Categorias e controle de Fornecedores com exclusão lógica (preservando o histórico).
- Controle Inteligente de Estoque: Cadastro de catálogo com preços de custo/venda, entrada rápida de mercadorias, baixa automática no momento da venda e alertas visuais em tempo real quando um item atinge o estoque mínimo.
- Frente de Caixa (PDV): Realização ágil de vendas com carrinho dinâmico, cálculo automático de subtotais/totais, validação de saldo disponível e suporte a múltiplas formas de pagamento (PIX, Dinheiro, Cartão de Crédito e Cartão de Débito).
- Dashboard Gerencial e Relatórios: Painel executivo com indicadores de faturamento total, ticket médio, valor imobilizado em estoque, ranking dos 5 produtos mais vendidos, consolidação por forma de pagamento e exportação de relatórios em formato CSV, além de persistência automática de dados em arquivos JSON.

Motivação para o desenvolvimento
Muitos comércios locais ainda operam com controles manuais em cadernos ou planilhas descentralizadas. Essa prática gera falhas recorrentes, como perda de vendas por ruptura de estoque não percebida, divergências no fechamento de caixa, dificuldade em identificar produtos de maior giro e retrabalho operacional.

Escolhi desenvolver este software para oferecer uma solução leve, intuitiva, sem custo de licenciamento de banco de dados complexo e acessível via navegador, aplicando na prática os fundamentos da Engenharia de Software, Programação Orientada a Objetos (POO) e Desenvolvimento Web Full-Stack.

Prints das Telas do Sistema
<img width="1914" height="948" alt="Captura de tela 2026-12-02 235220" src="https://github.com/user-attachments/assets/57a6e815-8181-475f-ad9b-9b6c99c9d76f" />
<img width="1913" height="946" alt="Captura de tela 2026-12-02 235549" src="https://github.com/user-attachments/assets/7417619e-0e82-4ac0-90a5-b425efbe1060" />
<img width="1914" height="946" alt="Captura de tela 2026-12-02 235601" src="https://github.com/user-attachments/assets/7760f89f-bf96-44a4-9ea6-cc855a47bdff" />
<img width="1913" height="945" alt="Captura de tela 2026-12-02 235614" src="https://github.com/user-attachments/assets/cdd06ccd-f1ab-495e-81e4-78368f2de1f8" />

2. REQUISITOS

Histórias de Usuário (Product Backlog) e Status de Entrega

(Sprint 1) - Configuração da Arquitetura Base
- História: Como desenvolvedor, quero estruturar o projeto com Maven, Spring Boot e arquitetura em camadas para garantir manutenibilidade.
- Critérios de Aceitação: Projeto compilando sem erros, servidor Tomcat embutido na porta 8080 e comunicação REST ativa.
- Status: Entregue

(Sprint 1) - Cadastro de Categorias
- História: Como operador, quero cadastrar categorias informando nome e descrição para organizar os produtos.
- Critérios de Aceitação: Validação de nome obrigatório, geração automática de ID único e retorno HTTP 200 OK.
- Status: Entregue

(Sprint 1) - Listagem e Inativação de Categorias
- História: Como operador, quero visualizar categorias ativas e poder inativá-las sem apagar dados históricos.
- Critérios de Aceitação: Listagem dinâmica via fetch e exclusão lógica (ativo = false).
- Status: Entregue

(Sprint 2) - Gestão de Fornecedores
- História: Como operador, quero cadastrar, listar e inativar fornecedores com Razão Social e CNPJ.
- Critérios de Aceitação: Validação de campos obrigatórios, persistência em repositório próprio e endpoints REST dedicados.
- Status: Entregue

(Sprint 2) - Catálogo de Produtos
- História: Como operador, quero cadastrar produtos vinculando-os a uma Categoria e a um Fornecedor.
- Critérios de Aceitação: Composição de objetos (Produto -> Categoria e Fornecedor), preços e saldo inicial.
- Status: Entregue

(Sprint 2) - Reposição e Alerta de Estoque Mínimo
- História: Como operador, quero ser alertado quando um produto atingir o estoque mínimo e registrar entradas rapidamente.
- Critérios de Aceitação: Método isEstoqueBaixo(), banner de alerta no topo da interface e endpoint PATCH de entrada.
- Status: Entregue

(Sprint 3) - Frente de Caixa (PDV) e Baixa de Estoque
- História: Como operador de caixa, quero adicionar itens a um carrinho, escolher o pagamento e finalizar a venda descontando o estoque.
- Critérios de Aceitação: Cálculo de totais, bloqueio de venda acima do estoque disponível e baixa automática via baixarEstoque().
- Status: Entregue

(Sprint 3) - Histórico e Resumo de Vendas
- História: Como gerente, quero consultar todas as vendas realizadas e o faturamento acumulado.
- Critérios de Aceitação: Endpoint /api/vendas/resumo, listagem detalhada dos itens vendidos e formas de pagamento.
- Status: Entregue

(Sprint 4) - Persistência de Dados em Arquivo (JSON)
- História: Como usuário, quero que os dados cadastrados permaneçam salvos mesmo após reiniciar o servidor.
- Critérios de Aceitação: Classe PersistenciaJsonUtil gravando e recuperando listas automaticamente na pasta dados/.
- Status: Entregue

(Sprint 4) - Dashboard Gerencial e Exportação CSV
- História: Como gerente, quero visualizar métricas consolidadas e exportar relatórios de estoque e vendas em CSV.
- Critérios de Aceitação: Painel inicial com ticket médio, Top 5 produtos e downloads diretos .csv.
- Status: Entregue

Requisitos Não-Funcionais (RNF)
- (Arquitetura Desacoplada): O backend deve expor uma API RESTful padronizada em JSON, totalmente independente da camada de apresentação web.
- (Portabilidade e Implantação Simplificada): O sistema deve empacotar o servidor web (Apache Tomcat) via Spring Boot, exigindo apenas o JDK 17+ para execução local sem necessidade de servidores externos.
- (Integridade de Dados / Exclusão Lógica): Nenhum registro de categoria, fornecedor ou produto deve ser removido fisicamente da memória/arquivo, garantindo rastreabilidade das vendas antigas.
- (Usabilidade e Responsividade): A interface web deve operar como uma Single Page Application (SPA) fluida, sem recarregamento de página, adaptando-se a diferentes resoluções de tela.
- (Persistência Leve e Sem Dependência de SGBD): Os dados devem ser serializados automaticamente em arquivos JSON UTF-8 locais (dados/*.json), evitando falhas de configuração de banco de dados em ambiente acadêmico/comercial leve.


3. GESTÃO DO PROJETO

Metodologia Utilizada
O projeto foi conduzido utilizando o framework ágil Scrum, organizado em ciclos iterativos e incrementais (Sprints) com entregas funcionais ao final de cada ciclo. O controle de versão seguiu práticas inspiradas no GitFlow, utilizando mensagens de commit semânticas (feat, chore, fix) no repositório sistema-controle-estoque-vendas-grupo4.

Números do Projeto
- Total de Sprints: 4 Sprints incrementais.
- Data de Kick-off: [Insira a data de início do projeto na disciplina]
- Duração Média das Sprints: cerca de 1 semana por ciclo.
- Cerimônias Realizadas: 4 Sprint Plannings, Daily Scrums de acompanhamento rápido, 4 Sprint Reviews (com demonstração do software rodando) e 4 Sprint Retrospectives.
- Volume de Entregas: 10 Histórias de Usuário (100% entregues), 25+ arquivos-fonte organizados em 6 pacotes Java e 3 arquivos estáticos de frontend.

Análise de Transbordos de Tarefas
Durante a execução do projeto, não houve transbordo de funcionalidades principais entre Sprints, pois o escopo de cada ciclo foi dimensionado de forma incremental e coesa. Entretanto, ocorreram pequenos ajustes técnicos pontuais dentro da própria Sprint 4 — especificamente a inclusão do método sincronizar() no VendaRepository para garantir a gravação imediata em JSON após cada venda e ajustes de codificação UTF-8 no .gitignore — que foram resolvidos antes do fechamento final.

Backlog Inicial vs. Backlog Final
- Backlog Inicial: Previa originalmente apenas o CRUD básico de categorias, fornecedores, produtos e o registro simples de vendas em memória.
- Backlog Final: Todo o escopo planejado inicialmente foi 100% executado. Além disso, durante as revisões de Sprint, o grupo incorporou melhorias de alto valor agregado que elevaram a maturidade do produto: persistência automática em arquivos JSON (substituindo a volatilidade da memória RAM), Dashboard Gerencial com KPIs e exportação de relatórios em CSV.


4. ANÁLISE E PROJETO DO SOFTWARE

Projeto Arquitetural
O sistema adota uma Arquitetura Web em Camadas (Layered Architecture) Desacoplada, dividida em duas grandes frentes que se comunicam exclusivamente via protocolo HTTP utilizando troca de mensagens no formato JSON:

1. Camada de Apresentação (Frontend SPA): Construída em HTML5, CSS3 e JavaScript puro (Vanilla JS). Consome os endpoints REST de forma assíncrona (Fetch API) e manipula o DOM dinamicamente.
2. Camada de Aplicação e Negócio (Backend REST API): Desenvolvida em Java 21 com Spring Boot 3, estruturada rigorosamente em 4 responsabilidades:
   - Controller: Exposição dos endpoints REST (@RestController), tratamento de requisições HTTP (GET, POST, PATCH, DELETE) e respostas JSON/CSV.
   - Service: Regras de negócio, validações de domínio, cálculos financeiros e orquestração entre repositórios.
   - Repository: Abstração de acesso e armazenamento de dados em memória sincronizados com disco.
   - Model & Util: Entidades de domínio orientadas a objetos e utilitário de serialização Jackson (PersistenciaJsonUtil).

Diagrama de Arquitetura:
+-------------------------------------------------------------------+
|                   CAMADA DE APRESENTAÇÃO (FRONTEND)               |
|          Navegador Web (index.html + style.css + app.js)          |
+---------------------------------+---------------------------------+
                                  | HTTP / REST (JSON & CSV)
                                  v
+-------------------------------------------------------------------+
|                  CAMADA DE APLICAÇÃO (SPRING BOOT)                |
|  +-------------------------------------------------------------+  |
|  | Controllers: Categoria | Fornecedor | Produto | Venda | Dash|  |
|  +------------------------------+------------------------------+  |
|                                 v                                 |
|  +-------------------------------------------------------------+  |
|  | Services: Regras de Negócio, Validações e Baixa de Estoque  |  |
|  +------------------------------+------------------------------+  |
|                                 v                                 |
|  +-------------------------------------------------------------+  |
|  | Repositories & Model: EntidadeBase, Produto, Venda, etc.    |  |
|  +------------------------------+------------------------------+  |
+---------------------------------+---------------------------------+
                                  | Serialização Jackson
                                  v
+-------------------------------------------------------------------+
|                 CAMADA DE PERSISTÊNCIA (ARQUIVOS)                 |
|     dados/categorias.json | fornecedores.json | produtos.json     |
+-------------------------------------------------------------------+

Projeto de Componentes e Orientação a Objetos
A estrutura de pacotes foi organizada sob com.comercio.estoque seguindo o padrão Maven (src/main/java):

- model (Domínio e POO):
  EntidadeBase (Classe Abstrata): Centraliza os atributos comuns id (Long), dataCriacao (LocalDateTime) e ativo (boolean), aplicando Herança e Reuso de Código.
  Categoria e Fornecedor: Especializações de EntidadeBase.
  Produto: Especialização de EntidadeBase que aplica Composição ao referenciar objetos Categoria e Fornecedor, além de encapsular regras próprias como isEstoqueBaixo() e baixarEstoque(int qtd).
  Venda e ItemVenda: Modelam a transação comercial com relacionamento 1:N (uma venda contém uma lista de itens) e cálculo automático de totais.
- repository: CategoriaRepository, FornecedorRepository, ProdutoRepository e VendaRepository.
- service: CategoriaService, FornecedorService, ProdutoService e VendaService.
- controller: CategoriaController, FornecedorController, ProdutoController, VendaController e DashboardController.
- util: PersistenciaJsonUtil.

Propriedades de Projeto e Exemplos de Código
Para garantir baixo acoplamento e alta coesão, foram aplicadas boas práticas de Orientação a Objetos e Injeção de Dependências do Spring:

1. Encapsulamento de Regra de Domínio (Rich Domain Model):
Em vez de deixar a lógica de estoque espalhada nos controllers, a própria classe Produto protege a integridade do seu saldo:

public void baixarEstoque(int quantidade) {
    if (quantidade <= 0) {
        throw new IllegalArgumentException("Quantidade deve ser maior que zero.");
    }
    if (this.quantidadeEstoque < quantidade) {
        throw new IllegalStateException("Estoque insuficiente para o produto: " + this.nome);
    }
    this.quantidadeEstoque -= quantidade;
}

2. Herança via Classe Base Abstrata (EntidadeBase):
Evita duplicação de atributos de controle em todas as entidades do sistema:

public abstract class EntidadeBase {
    private Long id;
    private boolean ativo = true;
    // Getters e Setters encapsulados
}


5. CONCLUSÃO

Lições Aprendidas
- Engenharia de Software e Processos Ágeis: Dividir o desenvolvimento em Sprints curtas com entregas funcionais permitiu validar a arquitetura logo na primeira semana (Sprint 1) e evoluir gradualmente para regras de negócio complexas (PDV e Dashboard) sem quebrar o sistema existente.
- Arquitetura em Camadas e POO: A separação clara entre Controller, Service e Repository facilitou drasticamente a manutenção. Quando decidimos adicionar a persistência em arquivos JSON na Sprint 4, foi necessário alterar apenas a camada de repositório e utilitários, sem impactar uma única linha do frontend ou dos controllers.
- Versionamento Colaborativo: O uso disciplinado do Git/GitHub com .gitignore adequado e commits descritivos garantiu rastreabilidade de todas as evoluções entre as Sprints.

Dificuldades Encontradas e Superadas
1. Configuração de Ambiente e Classpath Maven no VS Code: No início do projeto, a estrutura de pastas precisou ser alinhada estritamente ao padrão Maven (src/main/java) para que o compilador Java e o Spring Boot reconhecessem as classes e dependências corretamente.
2. Conflitos de Sincronização Git e Encoding no Windows: Enfrentamos rejeição de push devido a histórico remoto inicial no GitHub, bloqueios temporários de arquivo causados pela sincronização do OneDrive sobre a pasta .git e problemas de codificação UTF-16LE gerada pelo PowerShell no .gitignore. Todos foram diagnosticados e resolvidos com padronização UTF-8 e comandos Git adequados.
3. Sincronização de Persistência entre Entidades: Garantir que a baixa de estoque realizada durante uma venda também atualizasse o arquivo produtos.json exigiu a criação de métodos explícitos de sincronização (sincronizar()) nos repositórios após operações de atualização.