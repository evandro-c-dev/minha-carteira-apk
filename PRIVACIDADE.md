# Política de privacidade — Minha Carteira

_Última atualização: 2 de janeiro de 2027._

O **Minha Carteira** é um app Android de controle financeiro pessoal, mantido
por Evandro ([@evandro-c-dev](https://github.com/evandro-c-dev)) como projeto pessoal. Esta página
explica, em linguagem simples, como o app trata os seus dados.

## Resumo

- Seus lançamentos, contas, transferências, cartões, faturas, metas, orçamentos, objetivos, dívidas e aplicações ficam **no seu celular**,
  na pasta privada do app.
- O app **não pede cadastro** e **não envia seus dados financeiros para um
  servidor do desenvolvedor**.
- Você só compartilha alguma coisa se exportar um arquivo (backup, PDF, Excel
  ou CSV) e enviá-lo para algum lugar por conta própria.
- Se você ativar a **criptografia** nas Configurações, os dados guardados no
  aparelho ficam criptografados e só abrem com o seu PIN ou com o código de
  recuperação.

## Quais dados o app guarda

Para funcionar, o app guarda localmente, no aparelho:

- lançamentos de ganhos e gastos (descrição, valor, categoria, datas,
  parcelas, recorrências e se já foram pagos);
- meta mensal, orçamentos por categoria e categorias personalizadas;
- contas que você cadastra no app (nome, tipo, saldo de partida e se a
  conta é reserva);
- transferências entre essas contas;
- cartões que você cadastra no app (nome, últimos 4 dígitos se você informar, limite, dia de fechamento e dia de vencimento);
- compras no cartão, parcelas, faturas e pagamentos de fatura;
- objetivos que você cria no app (nome, quanto quer juntar, prazo opcional e quanto já guardou) e as movimentações de guardar e retirar;
- dívidas que você cadastra no app (para quem você deve, quanto deve no total, valor da parcela, vencimentos e pagamentos);
- aplicações que você registra no app e suas movimentações (aportes e retiradas);
- preferências, como o tema claro/escuro e a folga da previsão;
- a previsão do app (quanto posso gastar) é calculada no próprio aparelho,
  a partir dos lançamentos, contas, cartões, objetivos e dívidas que você
  já registrou — nenhum dado novo é criado nem enviado para calculá-la;
- se você ativar o PIN de abertura, apenas um **hash** do PIN (não o PIN em
  texto), usado para conferir o código ao abrir o app. Se preferir, o
  desbloqueio pode ser feito pela credencial do próprio aparelho (digital,
  padrão ou senha da tela), conferida pelo Android — o app não recebe nem
  guarda a sua digital ou a senha da tela.

Os cartões do app também são só registros seus, guardados no aparelho. O app não tem acesso ao seu cartão de verdade, não faz compra nem paga fatura por você: ele só soma o que você lança. O mesmo vale para as aplicações: o app registra e acompanha o que você já investiu fora dele, sem investir por você nem recomendar investimento.

As contas do app são só registros seus, guardados no aparelho. Elas não têm
ligação com banco nenhum: o app não sabe seu saldo real, só soma o que você
lança.

O backup automático do Android está desligado para o app. O app mantém cópias
locais de segurança (últimos 5 backups) dentro da própria pasta privada, para
recuperação em caso de erro. Essas cópias não saem do aparelho e são apagadas
se o app for desinstalado.

A criptografia dos dados é **opcional** e vem desligada. Se você ativá-la,
os dados e as cópias locais de segurança ficam criptografados no aparelho.
Guarde bem o código de recuperação mostrado na ativação: **se você esquecer
o PIN e também perder o código de recuperação, os dados criptografados não
podem ser recuperados** — nem pelo desenvolvedor, porque não existe cópia
deles fora do seu celular.

## Backup, importação e exportação

- **Backup (JSON):** ao exportar, você escolhe onde salvar o arquivo e pode
  protegê-lo com uma **senha**. Se a criptografia dos dados estiver ativada,
  a senha é **obrigatória** na exportação. Um backup sem senha é um JSON
  legível: qualquer pessoa com acesso ao arquivo pode ler seus lançamentos.
  Guarde-o em lugar seguro, não o compartilhe e não esqueça a senha — sem
  ela, um backup protegido não pode ser importado. Um backup feito numa
  versão nova do app pode não abrir numa versão antiga, porque a versão
  antiga não conhece os dados novos (como objetivos e dívidas).
- **Importação (JSON, CSV e OFX):** o app lê apenas o arquivo que você
  selecionar no seletor do Android.
- **PDF, Excel e CSV:** os relatórios são gerados no aparelho e salvos onde
  você escolher. Esses arquivos não têm senha.

## Permissões

O app **não pede permissão de armazenamento** e não usa internet. Para
importar ou exportar, ele usa o seletor de arquivos do Android: só abre ou
salva o arquivo que você escolher, na pasta que você indicar. Ele não tem
acesso aos seus outros arquivos pessoais.

## O que o app não faz

- Não é um banco e não movimenta dinheiro de verdade. As contas dentro do
  app são só uma forma de organizar seus lançamentos; elas não acessam nem
  alteram suas contas bancárias.
- Não oferece recomendações de investimento.
- Não vende nem compartilha seus dados com terceiros.

## Seus dados, seu controle

- Para apagar tudo, use a opção de apagar os dados nas **Configurações** do
  app, ou desinstale o app — os dados locais e os backups automáticos são
  removidos junto.
- Arquivos que você exportou (backup, PDF, Excel, CSV) continuam onde você os
  salvou; apague-os manualmente se não quiser mais mantê-los.

## Dúvidas

Encontrou algo estranho ou tem uma dúvida sobre privacidade? Abra uma
[issue neste repositório](https://github.com/evandro-c-dev/minha-carteira-apk/issues),
sem incluir dados financeiros pessoais na mensagem.

Se esta política mudar, a nova versão será publicada nesta mesma página, com a
data de atualização alterada.
