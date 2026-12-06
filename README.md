# Consulta pública do patrimônio

Site estático, sem login, para consultar os bens etiquetados da NeuroDynamics em `patrimonio.neurodynamics.dev`. O QR Code da etiqueta leva a `patrimonio.neurodynamics.dev/<código>`; o `404.html` encaminha esse caminho para `/?codigo=<código>`, que a página consulta em `patrimonio_consultar()` no Supabase. Só aparecem os campos públicos do item.

## O que a página faz

- Valida o código antes de consultar: uma letra, três números, duas letras, o hífen e o dígito verificador (`K394TW-9`), sem as letras e os números que se confundem. O cálculo é o mesmo de `patrimonio_codigo_normalizar()`. Os códigos antigos `ND-000001` continuam valendo.
- Item encontrado: registro do bem (`PAT-0042`), o ID consultado e a peça em que está, os demais IDs do bem (um bem de várias peças tem um em cada), situação (em operação, aguardando manutenção, perdido), validade da calibração, cor do ID, tipo (equipe, pessoal ou comodato), foto, descrição, localização (e a movimentação em curso), responsável, SME, origem do recurso, campos do comodato (proprietário, número patrimonial, instruções de guarda, devolução), item principal e acessórios, contato por e-mail e WhatsApp e o PDF da ficha (o mesmo do SOMA, gerado por `membro.neurodynamics.dev/doc-nro.js`).
- Código válido sem item: informa que o código ainda não foi atribuído a nenhum item e que, se a etiqueta já estiver colada em um objeto, a associação não foi registrada no SOMA; oferece o aviso à equipe.
- ID substituído: informa e leva ao código novo. ID retirado: informa que não vale mais.
- Bem desfeito: informa a forma (descarte, doação, devolução, venda), o motivo e o histórico.
- Histórico público (SOMA 2.34.0): linha do tempo do bem com IDs, danos, manutenções, calibrações, conferências de inventário, movimentações, responsáveis, posse, acessórios e comentários públicos. Relatos e comentários internos não aparecem.
- Item perdido: destaca e oferece o aviso "Encontrei este item".
- Aviso à equipe por `patrimonio_identificacao_sinalizar()` (etiqueta comprometida, item encontrado ou outro assunto, com contato opcional). O banco limita a 5 avisos por etiqueta em 24 h e 60 por hora no total.

## Desenvolvimento

```sh
python3 -m http.server 8767 --bind 127.0.0.1
```

Abra `http://127.0.0.1:8767/?codigo=K394TW-9`. Não há etapa de build. A chave Supabase publicada é a anônima; as leituras e gravações públicas ficam limitadas às RPCs da migração do SOMA.

## Publicação

GitHub Pages na raiz da branch `main`, com `patrimonio.neurodynamics.dev` apontado para `neurodynamics-dev.github.io` (arquivo `CNAME`). As migrações `membro/db/2.32.0_patrimonio.sql` `membro/db/2.33.0_patrimonio_etiquetas_e_conjuntos.sql` e `membro/db/2.34.0_patrimonio_ids_historico_campanhas.sql` precisam estar aplicadas, nessa ordem, antes de publicar esta versão.

## IDs (etiquetas)

No SOMA, a etiqueta se chama **ID**. O ID não é o bem: o bem é o registro (`PAT-0042`), e o ID pode ser trocado ou retirado sem mudar o registro.


As etiquetas são geradas e impressas no SOMA (Patrimônio, Etiquetas), em lotes de 10 × 6 cm ou 2,5 × 1,5 cm, direto na Zebra Z400 em ZPL (pelo Zebra Browser Print, quando instalado, ou baixando o arquivo `.zpl`). Azul e amarela saem do mesmo arquivo, impressas em rolos de cor diferente; só a vermelha (comodato) tem arquivo próprio. Por isso o SOMA diz qual cor pegar, conforme o tipo do bem, e pede o código escrito na etiqueta.
