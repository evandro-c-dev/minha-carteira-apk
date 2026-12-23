# Política de privacidade — Minha Carteira

_Última atualização: 23 de dezembro de 2026._

O **Minha Carteira** é um app Android de controle financeiro pessoal, mantido
por [@jegbk](https://github.com/jegbk) como projeto pessoal. Esta página
explica, em linguagem simples, como o app trata os seus dados.

## Resumo

- Seus lançamentos, metas, orçamentos e investimentos ficam **no seu celular**,
  na pasta privada do app.
- O app **não pede cadastro** e **não envia seus dados financeiros para um
  servidor do desenvolvedor**.
- Você só compartilha alguma coisa se exportar um arquivo (backup, PDF ou
  Excel) e enviá-lo para algum lugar por conta própria.

## Quais dados o app guarda

Para funcionar, o app guarda localmente, no aparelho:

- lançamentos de ganhos e gastos (descrição, valor, categoria, datas,
  parcelas e recorrências);
- meta mensal, orçamentos por categoria e categorias personalizadas;
- investimentos e suas movimentações;
- preferências, como o tema claro/escuro;
- se você ativar o PIN de abertura, apenas um **hash** do PIN (não o PIN em
  texto), usado para conferir o código ao abrir o app.

O backup automático do Android está desligado para o app. O app mantém cópias
locais de segurança (últimos 5 backups) dentro da própria pasta privada, para
recuperação em caso de erro. Essas cópias não saem do aparelho e são apagadas
se o app for desinstalado.

## Backup, importação e exportação

- **Backup (JSON):** ao exportar, você escolhe onde salvar o arquivo. Ele é um
  JSON legível e **não tem senha**: qualquer pessoa com acesso ao arquivo pode
  ler seus lançamentos. Guarde-o em lugar seguro e não o compartilhe.
- **Importação (JSON, CSV e OFX):** o app lê apenas o arquivo que você
  selecionar no seletor do Android.
- **PDF e Excel:** os relatórios são gerados no aparelho e salvos onde você
  escolher.

## Permissões

O app pode pedir acesso ao armazenamento para salvar e abrir arquivos que você
exporta ou importa (backup, PDF, Excel, CSV/OFX). Ele não usa esse acesso para
ler seus outros arquivos pessoais.

## O que o app não faz

- Não é um banco, não movimenta dinheiro e não acessa suas contas bancárias.
- Não oferece recomendações de investimento.
- Não vende nem compartilha seus dados com terceiros.

## Seus dados, seu controle

- Para apagar tudo, use a opção de apagar os dados nas **Configurações** do
  app, ou desinstale o app — os dados locais e os backups automáticos são
  removidos junto.
- Arquivos que você exportou (backup, PDF, Excel) continuam onde você os
  salvou; apague-os manualmente se não quiser mais mantê-los.

## Dúvidas

Encontrou algo estranho ou tem uma dúvida sobre privacidade? Abra uma
[issue neste repositório](https://github.com/jegbk/minha-carteira-apk/issues),
sem incluir dados financeiros pessoais na mensagem.

Se esta política mudar, a nova versão será publicada nesta mesma página, com a
data de atualização alterada.
