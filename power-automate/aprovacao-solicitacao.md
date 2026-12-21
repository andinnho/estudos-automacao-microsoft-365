# Estudo: aprovação de solicitação no Power Automate

## Problema
Solicitações chegam por e-mail e se perdem sem registro de quem aprovou.

## Fluxo estudado
1. Gatilho: novo item em lista do SharePoint ou formulário do Microsoft Forms.
2. Ação: iniciar aprovação para o responsável.
3. Condição: aprovado ou rejeitado.
4. Ação: atualizar o status na lista e notificar o solicitante no Teams/e-mail.

## Aprendizados
- Registrar status e data da decisão na própria lista facilita auditoria.
- Mensagem de aprovação precisa trazer contexto suficiente para decidir sem abrir vários sistemas.
