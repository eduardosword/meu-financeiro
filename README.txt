MEU FINANCEIRO — versão 0.2

Instalação
- Substitua os arquivos do repositório GitHub Pages pelos arquivos desta pasta.
- Mantenha index.html, manifest.webmanifest e sw.js na raiz do repositório.
- No iPhone, abra o endereço do Pages no Safari e use Compartilhar > Adicionar à Tela de Início.
- Para atualizar a instalação, abra o site com internet uma vez; o service worker baixa os arquivos novos.

Privacidade
- Não há chamadas para APIs, bancos, analytics ou servidores de dados.
- Os lançamentos são criptografados com AES-GCM usando chave derivada por PBKDF2 e guardados no armazenamento local do navegador.
- O site público contém apenas o código. Não envie extratos nem dados pessoais ao GitHub.
- Duas contas são separadas por campo interno A/B e podem ser vistas consolidadas. Isso não cria isolamento jurídico/financeiro entre contas e não oculta dados dos bancos.
- A hospedagem do código no GitHub Pages significa que o código do app fica público. Os dados do cofre não são enviados ao GitHub.

Recursos nesta versão
- Senha principal, cofre criptografado local.
- Ganhos, despesas, contas A/B, visão consolidada e transferências.
- Lançamentos pendentes e pagos/recebidos com data efetiva.
- Recorrência mensal (cria até 11 ocorrências futuras).
- Categorias, prioridade de contas da casa, chave Pix/linha digitável com cópia.
- Campos de cartão/banco e empresa de empréstimo.
- Investimentos com saldo total informado (rendimento já incluído) e metas.
- Resumo anual, gráfico por categorias, limite mensal.
- Exportação CSV compatível com Excel e backup criptografado.

Limitações importantes
- A importação/leitura automática de PDF ainda não está incluída.
- Exportação é CSV, não arquivo XLSX nativo.
- O backup JSON é criptografado, mas guarde-o com segurança; sem a senha não há recuperação.
- Os dados ficam no armazenamento do Safari/PWA. Limpar dados do site ou perder o aparelho sem backup pode causar perda.
- O armazenamento local não garante invisibilidade absoluta: alguém com acesso ao aparelho desbloqueado, backups do sistema ou vulnerabilidades pode ter acesso.
- O app não impede bancos, governo ou autoridades de obterem registros mantidos pelas próprias instituições.
- Não use esta versão como ferramenta de sigilo contra instituições ou autoridades.
