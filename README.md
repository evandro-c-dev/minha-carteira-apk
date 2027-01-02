# Minha Carteira

<p align="center">
  <img src="icon.png" width="96" alt="Ícone do Minha Carteira">
</p>

App Android de controle financeiro pessoal que eu faço para aprender
Python e Kivy — e uso no meu dia a dia. Este repositório é onde publico
o APK de cada versão; o código fica em repositório privado.

É um projeto pessoal, em evolução: pode mudar de visual e de recursos
entre versões, e não é produto financeiro nem recomenda investimento.

## Como é o app

<p>
  <img src="media/screenshots/menu.png" width="240" alt="Resumo do mês">
  <img src="media/screenshots/contas.png" width="240" alt="Suas contas">
  <img src="media/screenshots/transferencia.png" width="240" alt="Transferência entre contas">
  <img src="media/screenshots/cartoes.png" width="240" alt="Cartões e fatura">
</p>

Prints com dados fictícios.

## Download

[Baixar a versão mais recente](https://github.com/evandro-c-dev/minha-carteira-apk/releases/latest/download/Minha-Carteira.apk)
(Android 7.0 ou superior)

Versões anteriores ficam nas [releases](https://github.com/evandro-c-dev/minha-carteira-apk/releases),
cada uma com o que mudou.

## O que tem no app

- Contas separadas (PicPay, banco, dinheiro, reserva) com saldo de cada uma, quanto está disponível para usar e quanto tem no total.
- Transferência entre contas sem virar gasto ou ganho.
- Cartões de crédito com limite usado e disponível, fatura aberta, fechada e próxima, e parcelas futuras.
- Compra no cartão à vista ou parcelada, contando como gasto no mês da compra.
- Pagar fatura total, parcial ou agendado saindo de uma conta, sem duplicar o gasto, e estorno sem apagar a compra do histórico.
- Ganhos e gastos por categoria, à vista ou parcelados, com vencimento e repetição (semanal, mensal fixa etc.), cada um na sua conta. Dá para marcar pendente como pago ou recebido com um toque, conferindo valor, conta e data, e o app mostra o que está vencido ou vencendo.
- Meta mensal de gastos e limite por categoria, com alerta quando estoura.
- Fluxo de caixa, compromissos dos próximos meses e comparativo entre meses.
- Previsão e Posso gastar: o cartão Posso gastar mostra quanto dá para gastar nos próximos 30 dias sem mexer na reserva, e a página Previsão mostra a projeção dia a dia, os compromissos e as entradas previstas, a folga e o Como calculamos. Dá para simular um gasto numa conta ou num cartão só como teste, sem salvar nem lançar. Previsão é estimativa a partir do que você lançou, não certeza.
- Objetivos: guardar dinheiro para uma coisa com nome e valor, acompanhando quanto já guardou e quanto falta. Guardar não é gasto e retirar não é ganho: o guardado sai do disponível e do Posso gastar, mas continua no saldo total. Objetivo é diferente da meta de gastos, que só limita quanto gastar no mês.
- Dívidas: cadastrar para quem você deve, quanto deve no total e as parcelas, acompanhar o saldo devedor e pagar parcela ou quitar saindo de uma conta, uma única vez, sem duplicar uma compra já lançada. Juros e multa só entram se você lançar.
- Aplicações: registro de aportes, retiradas e valor atual do que você já investiu fora do app.
- Histórico com busca, importação de extrato e de fatura em CSV/OFX para a conta ou o cartão certo e exportação em PDF, Excel e CSV.
- Backup local com opção de senha, PIN de abertura e criptografia dos dados no aparelho, para quem quiser ativar.
- Tema claro e escuro.

## Como instalar

1. Baixe o `Minha-Carteira.apk` pelo link acima.
2. Abra o arquivo no celular.
3. Se o Android pedir, permita instalar a partir desta fonte (navegador ou
   arquivos). É o passo normal para APK fora da Play Store, e o aviso de
   "fonte externa" também é esperado.
4. Toque em **Instalar**.

Para atualizar, baixe a versão nova pelo mesmo link e instale por cima.

## Privacidade e avisos

- Seus dados ficam no seu aparelho; o app não pede cadastro. Detalhes em
  [PRIVACIDADE.md](PRIVACIDADE.md).
- Baixe o APK só daqui. Cópia vinda de outro lugar pode ter sido adulterada.
- Achou um bug ou uma falha de segurança? Abra uma
  [issue](https://github.com/evandro-c-dev/minha-carteira-apk/issues/new/choose)
  (sem dados financeiros pessoais) ou veja [SECURITY.md](SECURITY.md).

---

Feito por [Evandro](https://github.com/evandro-c-dev), em Python + Kivy.
