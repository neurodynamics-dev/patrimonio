# Consulta pública do patrimônio

Site estático de consulta sem login para os bens etiquetados da NeuroDynamics. A página lê o código do QR Code, consulta `patrimonio_consultar()` no Supabase e apresenta somente os campos públicos do item. A identificação comprometida pode ser sinalizada por `patrimonio_identificacao_sinalizar()`.

## Desenvolvimento

```sh
python3 -m http.server 8767 --bind 0.0.0.0
```

Abra `http://127.0.0.1:8767/?codigo=7G3N-J4C8-XW5R`. Os códigos têm o padrão do Authenticator: 12 caracteres sorteados, em três grupos de quatro, sem I, L, O ou U. O site não tem etapa de build. A chave Supabase publicada é uma chave anônima e as leituras e gravações públicas ficam limitadas às RPCs da migração do SOMA.

## Publicação

Ative GitHub Pages na raiz da branch `main` e aponte `patrimonio.neurodynamics.dev` para `neurodynamics-dev.github.io`. A migração `membro/db/2.32.0_patrimonio.sql` precisa estar aplicada e publicada antes desta página.

## Etiquetas

Veja a [proposta das seis variantes](proposta-etiquetas.html): equipe em azul, bens pessoais em amarelo e comodato em laranja, nos tamanhos 10 × 6 cm e 2,5 × 1,5 cm. Os códigos definitivos são sorteados pelo SOMA no mesmo padrão aleatório de 12 caracteres do Authenticator (`XXXX-XXXX-XXXX`); os da página de proposta são ilustrativos. A impressão abre o diálogo do navegador e aceita salvar em PDF ou enviar ao driver da Zebra. Confirme o perfil do driver e a mídia antes de imprimir grandes quantidades.
