# Consulta pública do patrimônio

Site estático de consulta sem login para os bens etiquetados da NeuroDynamics. A página lê o código do QR Code, consulta `patrimonio_consultar()` no Supabase e apresenta somente os campos públicos do item. A identificação comprometida pode ser sinalizada por `patrimonio_identificacao_sinalizar()`.

## Desenvolvimento

```sh
python3 -m http.server 8767 --bind 0.0.0.0
```

Abra `http://127.0.0.1:8767/?codigo=ND-000001`. O site não tem etapa de build. A chave Supabase publicada é uma chave anônima e as leituras e gravações públicas ficam limitadas às RPCs da migração do SOMA.

## Publicação

Ative GitHub Pages na raiz da branch `main` e aponte `patrimonio.neurodynamics.dev` para `neurodynamics-dev.github.io`. A migração `membro/db/2.32.0_patrimonio.sql` precisa estar aplicada e publicada antes desta página.

## Etiquetas

O SOMA gera lotes para impressão em 10 × 6 cm e 2,5 × 1,5 cm. Cada lote usa uma cor e um tamanho; a impressão abre o diálogo do navegador e aceita salvar em PDF ou enviar ao driver da Zebra. Confirme o perfil do driver e a mídia antes de imprimir grandes quantidades.
