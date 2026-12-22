# Átrio

App de palácio da memória: guarde o que importa em lugares que você já conhece.

**Código aberto (open source), sob a [licença MIT](LICENSE).** Você pode usar, estudar, modificar e redistribuir, inclusive em projetos comerciais. Basta manter o aviso da licença.

**[Baixar o APK para Android](https://github.com/yHeyDark/atrio/raw/main/atrio-0.1.1.apk)** (versão 0.1.1, 31 MB) · **[Ver a página do projeto](https://atrio-amber-two.vercel.app/)**

<p>
  <img src="telas/palacios.png" width="220" alt="Lista de palácios">
  <img src="telas/editor.png" width="220" alt="Editor de um palácio">
  <img src="telas/percurso2.png" width="220" alt="Resposta revelada em um percurso">
  <img src="telas/progresso.png" width="220" alt="Tela de progresso">
</p>

## O que o app faz

- Transforma cômodos e caminhos conhecidos em estações, na ordem que você quiser
- Guarda em cada estação um item e a imagem mental que ajuda a lembrar
- Treina o percurso, uma estação por vez, com a resposta escondida
- Mostra a sequência de dias, a taxa de acerto e os itens mais difíceis

Funciona sem conta e guarda os dados só no celular. Desinstalar o app apaga os dados.

## Instalar no Android

1. Baixe o APK pelo celular.
2. Abra o arquivo e autorize a instalação pelo navegador. O Android avisa porque o app não vem da Play Store.
3. Abra o app e informe seu nome para começar.

## Rodar o código

O app é feito em [Flutter](https://docs.flutter.dev/get-started/install) e fica na pasta [`app/`](app).

```bash
git clone https://github.com/yHeyDark/atrio.git
cd atrio/app
flutter pub get
flutter test
flutter run
```

Para gerar o APK: `flutter build apk --release`.

## Contribuir

Achou um problema ou tem uma ideia? Abra uma [issue](https://github.com/yHeyDark/atrio/issues) ou envie um pull request.

## Créditos

Design e desenvolvimento: [Derik Rocha](https://github.com/yHeyDark).

As fontes Space Grotesk e Inter usam a SIL Open Font License, e o texto de cada uma está em `app/assets/`.
