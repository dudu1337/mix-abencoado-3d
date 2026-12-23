# mix-abencoado-3d

Arquivos do replay 3D do [Mix Abençoado](https://mixabençoado.com.br): os mapas, modelos e sons que o site carrega pra mostrar as jogadas do nosso mix de CS2 no navegador.

Aqui só tem arquivo pronto. O código do player fica no repositório do site, em `src/components/scene3d/`.

| Caminho | O que é |
|---|---|
| `<mapa>_v4.m3d.gz` | Geometria, luz e texturas pequenas. O lance abre com isso |
| `<mapa>_v4_hd.bin` | Texturas nítidas, que chegam com o lance já rodando |
| `<mapa>_v4_m*` | Versões pro celular |
| `agents/`, `moves_v1.bin.gz` | Jogadores e animações |
| `weapons/`, `vm/` | Armas e mãos em primeira pessoa |
| `sounds/`, `snd/` | Tiros, passos, recargas e acertos |
| `scenes/` | Os lances, um arquivo por jogada |

Servido pelo GitHub Pages em `https://dudu1337.github.io/mix-abencoado-3d/`. Ao trocar um arquivo, suba o número `V` em `src/data/maps3d.ts` no site.

## Créditos

Mapas, modelos e sons vêm do Counter-Strike 2 e são da Valve. Projeto de fãs, sem fins lucrativos e sem ligação com a Valve.
