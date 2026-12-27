# Corrigir a instalação da versão Android

O log enviado mostra que a geração do APK falhou no `npm ci`, antes da compilação. Nesta cópia do projeto, os dois plugins citados estão no `package.json`, mas não no `package-lock.json`.

## Correção
1. Sincronizar o arquivo de dependências do npm usando o gerenciador de pacotes, sem editar o lockfile manualmente e sem atualizar pacotes não relacionados.
2. Verificar que a instalação limpa aceita os arquivos sincronizados e conferir a compilação do app.
3. Salvar a correção no histórico. Depois que ela chegar ao GitHub, executar novamente o fluxo de geração do APK.

## Limite da verificação
A instalação e a compilação local não confirmam a assinatura nem a geração final do APK; essa confirmação depende de uma nova execução no GitHub Actions.
