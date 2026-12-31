# Simulador Pelican na web

Aqui fica só o site pronto do Simulador Pelican, que simula a aplicação aérea do Pelican 2 sobre imagem de satélite e estima rendimento, voos e tempo.

> **Leia antes de usar.** Este é um projeto independente. Não tem vínculo com a Pyka, nem aprovação ou apoio dela. Serve só para estimar rendimento. **Não use para planejar, liberar ou conduzir voo**, nem para conferir peso, pista ou desempenho: para isso valem o manual do avião e o operador responsável. Pelican e Pyka são marcas dos seus donos e aparecem aqui só para dizer de que avião se trata.

As contas são feitas no seu navegador. Áreas e registros de voo que você abre não são enviados a lugar nenhum. O site busca a imagem de satélite (EOX, ou Esri se você cadastrar uma chave) e o relevo (Terrain Tiles, na AWS); esses serviços recebem a região do mapa que você está vendo.

A fazenda que aparece ao abrir é inventada.

Créditos: [Sentinel-2 cloudless](https://s2maps.eu), por EOX IT Services GmbH (contém dados Copernicus Sentinel modificados de 2016 e 2017), CC BY 4.0. As imagens de 2018 a 2025, também da EOX, são CC BY-NC-SA 4.0: só para uso não comercial. Céu do 3D: [Kloofendal 43d Clear](https://polyhaven.com/a/kloofendal_43d_clear_puresky), da Poly Haven, CC0. Relevo: [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/), com dados das fontes listadas na [página de atribuição](https://github.com/tilezen/joerd/blob/master/docs/attribution.md). Licença [MIT](LICENSE.txt); as bibliotecas usadas estão nos arquivos `.LEGAL.txt`.
