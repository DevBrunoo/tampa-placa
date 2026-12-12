# Tampa Placa

O Tampa Placa é um app web estático para ocultar placas de carros em fotos de anúncios de venda. Todo o processamento acontece no navegador: a foto não é enviada a nenhum servidor.

## Como usar

1. Abra o app e escolha uma foto ou arraste-a para a área indicada.
2. Selecione **Tarja**, **Pixelado** ou **Logo**.
3. Arraste sobre cada placa para marcar a área. É possível marcar várias.
4. Use **Desfazer** para remover a última área ou **Limpar** para recomeçar.
5. Selecione **Baixar foto** para salvar a imagem pronta.

## Recursos

- Funciona localmente no navegador, sem dependências, frameworks ou serviços externos.
- Redimensiona fotos para que o maior lado tenha no máximo 3200 px.
- Oferece tarja com texto e cor personalizáveis, pixelização e aplicação de logo.
- Permite marcar múltiplas áreas, desfazer a última marcação e limpar todas.
- Exporta em JPEG e remove os metadados originais, incluindo dados GPS.
- Interface responsiva, com suporte a tema claro e escuro.

## Rodar localmente

Abra `index.html` diretamente no navegador. Para servir o arquivo localmente, também é possível executar:

```sh
python3 -m http.server 8000
```

Depois, acesse <http://localhost:8000>.

## Publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
4. Acesse <https://devbrunoo.github.io/tampa-placa/>.

## Ideias futuras

- Permitir reposicionar e redimensionar áreas já marcadas.
- Oferecer mais estilos de tarja e controles de intensidade da pixelização.
- Adicionar pré-visualização antes de baixar.

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE).
