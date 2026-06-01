# adb-studio-digital-ia
Aqui está o conteúdo atualizado para o seu arquivo README.md, estruturado especificamente para a arquitetura que você definiu para a ADB Studio Digital.

ADB Studio Digital IA 🚀
Este repositório contém a configuração e os manifestos de deploy para a infraestrutura de Inteligência Artificial da ADB Studio Digital. O projeto utiliza o LibreChat como interface centralizada, conectada ao ecossistema do OpenRouter.

🏗️ Arquitetura Distribuída
Para otimizar o hardware disponível e garantir a performance, o sistema foi projetado para rodar em dois nós distintos na rede local:

Host de Aplicação (A32): Responsável por servir o frontend e o backend do LibreChat.

Host de Dados (POCO): Instância dedicada de MongoDB para persistência do histórico de conversas e configurações.

Provedor de Modelos: Integração direta com OpenRouter, permitindo o uso de modelos como Claude 3.5 Sonnet, DeepSeek V3 e opções gratuitas utilizando o saldo de créditos da agência.

🛠️ Tecnologias
Docker & Docker Compose: Orquestração de containers para deploy rápido e isolado.

LibreChat: Interface de chat open-source com suporte a múltiplos endpoints.

MongoDB: Banco de dados NoSQL para armazenamento de documentos de chat.
