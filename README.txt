# Meu Financeiro — protótipo local

## O que esta versão já faz
- Interface responsiva para celular, em português e R$.
- Duas contas (A e B) e visão consolidada dentro do app.
- Senha principal e criptografia AES-GCM com chave derivada via PBKDF2.
- Lançamento de ganhos e despesas, com status pago/pendente.
- Atualização de saldo de investimentos sem somar rendimento novamente.
- Resumo anual, categorias, limite mensal e exportação CSV compatível com Excel.
- Service worker para cache offline quando servido por HTTPS.

## Limitações importantes desta primeira versão
- Ainda não importa nem interpreta PDFs. Isso será feito em etapa posterior, com processamento local no aparelho.
- Ainda não implementa recorrências, baixa com data efetiva, prioridades, cartões, empréstimos, metas e gráfico mensal completo.
- O armazenamento criptografado usa o armazenamento local do navegador. Limpar os dados do Safari pode apagar o cofre. Não há recuperação de senha.
- O app não faz chamadas a APIs externas nem integrações bancárias. O service worker só baixa/cacheia os próprios arquivos do app.
- CSV é exportado localmente; não é XLSX nativo.

## Instalação no iPhone
Para instalar como PWA, os arquivos precisam ser servidos por HTTPS. O Safari permite então “Compartilhar” → “Adicionar à Tela de Início”.
A publicação dos arquivos estáticos em HTTPS significa que o servidor entrega o código do app, mas não precisa receber dados financeiros. Para a exigência mais rígida de zero comunicação externa após a instalação, desligue a conexão e teste o funcionamento offline.
Sem Mac, criar um app iOS nativo assinado e distribuível diretamente não é viável pelo fluxo comum; esta versão é PWA.

## Segurança
Nenhum app pode garantir risco zero. A senha protege os dados armazenados neste navegador, mas o ambiente do aparelho, cópias de segurança e vulnerabilidades do sistema estão fora do controle do app. Não use este protótipo para guardar senhas bancárias, números completos de cartão ou credenciais.
