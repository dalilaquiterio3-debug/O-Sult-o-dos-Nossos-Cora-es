# Landing Page + Área de Membros - O Sultão dos Nossos Corações

## Design & Estilo
- [x] Configurar paleta de cores (dourado, vermelho, bordô) em index.css
- [x] Importar fontes elegantes (Google Fonts) para estética romântica turca
- [x] Criar sistema de design tokens (espaçamento, sombras, bordas)
- [x] Definir temas de animação e transições suaves

## Landing Page - Componentes Principais
- [x] Seção Hero com título, subtítulo e CTA principal
- [x] Seção de Benefícios com ícones e descrições
- [x] Galeria de imagens/posters promocionais (placeholder)
- [x] Seção de Depoimentos com avaliações de leitoras
- [x] Formulário de Lead Magnet (captura de e-mail)
- [x] Seção "Sobre o Ebook" com sinópse e público-alvo
- [x] Contador de Prova Social (leitoras que compraram)
- [x] Rodapé com links para redes sociais

## Landing Page - Funcionalidades
- [x] Botão de compra com link externo (Hotmart/Eduzz)
- [x] Integração de formulário de e-mail com backend
- [x] Validação de e-mail no formulário
- [x] Animações de scroll e efeitos visuais
- [x] Design totalmente responsivo (mobile, tablet, desktop)

## Área de Membros - Autenticação & Acesso
- [x] Sistema de autenticação com Manus OAuth (já disponível no template)
- [x] Página de login para membros (via Manus OAuth)
- [x] Gestão de permissões de acesso (membro vs não-membro)
- [ ] Verificação de status de compra/assinatura
- [x] Redirecionamento automático para login se não autenticado

## Área de Membros - Dashboard
- [x] Dashboard principal com boas-vindas personalizado
- [x] Perfil de membro com informações pessoais
- [x] Histórico de compras/acessos (placeholder)
- [ ] Preferências e configurações de conta
- [x] Opção de logout

## Área de Membros - Conteúdo Exclusivo
- [x] Biblioteca de capítulos/conteúdo exclusivo (interface)
- [x] Galeria de bônus (guias, templates, recursos)
- [x] Vídeos tutoriais ou aulas exclusivas (página completa)
- [ ] Comunidade/fórum para membros
- [ ] Recursos para download (PDFs, e-books complementares)

## Página de Vídeos
- [x] Página de vídeos exclusivos com filtro por categoria
- [x] Player de vídeo com controles (play, pause, volume, fullscreen)
- [x] Grid de vídeos com thumbnail, duração e instrutor
- [x] Modal para assistir vídeos
- [x] Link na página de membros para acessar vídeos
- [x] Design responsivo e integrado com a paleta de cores

## Banco de Dados
- [x] Tabela de usuários (com campos de membro)
- [x] Tabela de membros (status, data de compra, plano)
- [x] Tabela de conteúdo exclusivo
- [x] Tabela de leads (e-mails capturados)
- [x] Tabela de transações/pagamentos

## Backend - tRPC Procedures
- [x] Procedimento para capturar e-mail (lead magnet)
- [ ] Procedimento para listar conteúdo exclusivo
- [ ] Procedimento para atualizar perfil de membro
- [ ] Procedimento para verificar status de membro
- [ ] Procedimento para registrar acesso a conteúdo

## Integração com Plataformas de Pagamento
- [ ] Integração com Hotmart/Eduzz (webhook para confirmar compra)
- [ ] Atualização automática de status de membro após pagamento
- [ ] Sincronização de dados de compra com banco de dados local

## Testes & Validação
- [x] Testes unitários para procedimento de captura de e-mail
- [ ] Testar fluxo de autenticação
- [ ] Testar acesso a conteúdo exclusivo
- [ ] Validar responsividade em diferentes dispositivos
- [ ] Testar integração com plataforma de pagamento
- [ ] Verificar performance e Core Web Vitals

## Integração com Hotmart
- [x] Criar endpoint de webhook para receber notificações de compra
- [x] Implementar validação de assinatura do webhook
- [x] Sincronizar dados de compra com tabela transactions
- [x] Atualizar status de membro automaticamente após compra
- [ ] Configurar credenciais da Hotmart (API Key, Secret) - Aguardando do usuário
- [ ] Criar procedure tRPC para verificar status de membro
- [ ] Implementar fluxo de acesso condicional (membro vs não-membro)
- [ ] Testar integração com webhook simulado
- [ ] Documentar processo de configuração da Hotmart

## Segurança & Validação
- [ ] Validar tokens de webhook
- [ ] Implementar rate limiting para endpoints sensíveis
- [ ] Criptografar dados sensíveis de transação
- [ ] Adicionar logging de eventos de pagamento
- [ ] Implementar retry logic para falhas de webhook

## Testes de Integração
- [ ] Testar fluxo completo de compra
- [ ] Testar sincronização de dados
- [ ] Testar acesso à Área de Membros após compra
- [ ] Testar casos de erro e falhas
- [ ] Testar segurança de webhooks

## Sistema de Comentários em Vídeos
- [x] Criar tabela de comentários no banco de dados
- [x] Implementar componente de seção de comentários
- [x] Criar tRPC procedure para listar comentários
- [x] Criar tRPC procedure para adicionar comentário
- [x] Implementar validação de comentários (spam, comprimento)
- [x] Adicionar suporte a respostas em comentários (threads)
- [x] Implementar sistema de likes/reações em comentários
- [ ] Adicionar moderação de comentários (admin)
- [ ] Implementar notificações para respostas
- [x] Adicionar avatar de usuário nos comentários
- [ ] Testar fluxo completo de comentários
