📈 WhatsApp Automation Ecosystem (BPA)
Este repositório contém uma solução completa de Business Process Automation (BPA) projetada para otimizar a comunicação corporativa e a gestão de indicadores em tempo real. Utilizando uma arquitetura containerizada, o sistema integra o n8n como orquestrador, a Evolution API para interface com o WhatsApp e o Google Sheets como backend de dados.

🏗️ Arquitetura do Sistema
O ecossistema é orquestrado via Docker Compose, garantindo portabilidade e isolamento de dependências. A solução foi otimizada para execução em servidores Linux (Debian) de alta performance, com foco em estabilidade e segurança digital.

Componentes Principais:
n8n (Latest): Motor de automação responsável pela lógica de negócio e integração de APIs.

Evolution API (v2.3.7): Gateway robusto para comunicação via WhatsApp Business.

PostgreSQL (v15): Banco de dados relacional para persistência de logs e estados da API.

Google Sheets API: Interface de armazenamento para feedbacks e consulta de metas.

🚀 Workflows Implementados
1. Gestão de Feedback (Incoming)
Fluxo reativo que processa mensagens recebidas de motoristas e colaboradores.

Lógica: Filtra mensagens originadas externamente, formata o número de telefone e sanitiza o texto.

Ação: Registra automaticamente no Google Sheets com status "Pendente" para acompanhamento gerencial.

2. Disparo de Metas e Indicadores (Outgoing)
Fluxo agendado para envio de resultados diários (Rating, Dispersão, TR, etc.).

Mimetismo Humano: Utiliza o nó Wait com tempo aleatório e o status presence: composing para reduzir riscos de bloqueio e melhorar a experiência do usuário.

Extração de Dados: Consome dados de uma planilha publicada em CSV, garantindo que as informações estejam sempre atualizadas.

🛠️ Tecnologias e Hard Skills
Infraestrutura: Docker, Docker Compose, Linux/Debian.

Linguagens: JavaScript (Node.js) para manipulação de campos e Python para scripts de suporte.

Segurança: Implementação de Webhooks globais com autenticação via API Key.

Gestão de TI: Design de sistemas escaláveis aplicados ao ambiente da Dissobel.
