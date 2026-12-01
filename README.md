# Cofrim — site e versão web

Página do [Cofrim](https://cofrim.github.io/cofrim-web/), app de finanças pessoais em português, e a versão web do
app em <https://cofrim.github.io/cofrim-web/app/>, servidas pelo GitHub Pages.

## O que tem aqui

- `index.html`: a página do app.
- `privacidade.html`: a política de privacidade (a que o Google confere na tela de consentimento).
- `amigos.json`: a lista do Pro de amigo do app da Google Play (cofrim-playstore, js/pro.js), só com códigos SHA-256
  derivados dos e-mails, gerada por `node scripts/amigos.js <e-mails…>` daquele repositório; mudar a lista não pede
  versão nova do app.
- `app/`: a versão web do app (as mesmas telas do Android, com instalação como app no iPhone e no computador).

Os arquivos são publicados pelo fluxo "Publicar" do repositório do código (`cofrim-app`, privado); não edite à mão,
a próxima publicação substitui.

## O que o Cofrim faz

- **Ganhos, gastos e contas:** lançamentos fixos, anuais, parcelados e avulsos; contas a vencer com aviso; cartões com
  fatura; vales (refeição, alimentação, transporte); transferências entre contas; etiquetas e busca em todos os meses.
- **Resumo do mês e do ano:** saldo, gastos por categoria, por banco e por forma de pagamento, calendário de gastos,
  gráfico de ganhos e gastos e previsão dos próximos meses.
- **Saúde financeira:** uma nota de 0 a 100 do mês, com o que pesa e dicas para melhorar.
- **Orçamento e previsões:** limite por categoria e previsões de gasto até um dia do mês, com avisos.
- **Investimentos e metas:** renda fixa com CDI, Selic e IPCA, ações e FIIs com cotação, proventos e metas.
- **Financiamentos e empréstimos:** parcelas, saldo devedor e simulação de quitação.
- **Assistente:** perguntas sobre os seus números e lançamentos por texto ("mercado 45 pix") ou voz, calculados no
  próprio aparelho.
- **Central de notificações** e, no Android, lembretes, widgets, bloqueio com senha ou biometria e sugestões de
  lançamento pelas notificações de bancos, carteiras e vales.
- **Do seu jeito:** tema claro ou escuro, cores, fundo animado, mais de 160 temas especiais com mascote próprio, modo
  divertido, idiomas português, inglês e espanhol.
- **Conta compartilhada:** os mesmos dados em dois celulares (casal ou família).
- **Cópias:** sincronização com o Google Drive, versões salvas, cópia em arquivo, planilha do Google, .xlsx e PDF.
- **Modo demonstração:** dá para testar tudo com dados fictícios, sem conta.

## Como instalar

- **Android:** baixe o APK da versão mais recente em <https://github.com/cofrim/cofrim-updater/releases/latest> e
  abra o arquivo no celular. Depois de instalado, o app se atualiza sozinho.
- **iPhone:** abra <https://cofrim.github.io/cofrim-web/app/> no Safari e toque em Compartilhar › Adicionar à Tela de
  Início.
- **Computador:** abra <https://cofrim.github.io/cofrim-web/app/> no navegador (Chrome ou Edge oferecem "Instalar").

## Privacidade

O Cofrim não tem servidor. Os dados ficam no aparelho e, quando você entra com a conta Google, numa área privada do
app no seu Google Drive, que só o Cofrim acessa. Nada é vendido nem enviado a terceiros; as sugestões do banco são
lidas e guardadas só no celular. Política de privacidade: <https://cofrim.github.io/cofrim-web/privacidade.html>.

O que mudou em cada versão: nas notas de cada [release](https://github.com/cofrim/cofrim-updater/releases) ou na
tela "Novidades da versão" do próprio app.
