# Avisa-familia-toque — app Android

Projeto Android (Kotlin + WebView) gerado para empacotar **https://avisa-familia-toque.base44.app/login?returnTo=%2F&from_url=%2F**.

- Pacote: `app.base44.avisafamiliatoque`
- Cor principal: `#ff00ea`

## Opção 1 — compilar na nuvem (grátis, sem instalar nada)

1. Crie um repositório novo no GitHub e envie todos os arquivos desta pasta (o arquivo `.github/workflows/build-apk.yml` precisa ir junto).
2. Abra a aba **Actions** do repositório e rode o workflow **Build APK**.
3. Em 2 a 4 minutos, abra a execução concluída e baixe o artefato **app-debug-apk**.
4. Descompacte e instale o `app-debug.apk` no aparelho (é preciso permitir "instalar apps desconhecidos").

## Opção 2 — Android Studio

1. Abra o Android Studio e escolha **Open** nesta pasta.
2. Aguarde o Gradle sincronizar (ele baixa o SDK necessário).
3. Menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. O APK fica em `app/build/outputs/apk/debug/`.

## Publicar na Play Store

O APK de debug serve para testar no aparelho. Para publicar, gere um build de release assinado:
`Build → Generate Signed Bundle / APK` e crie sua chave de upload. O ícone de 512px está em `store-icon-512.png`.

## Ajustes rápidos

- URL, nome e recursos: constantes no topo de `app/src/main/java/app/base44/avisafamiliatoque/MainActivity.kt`.
- Cor do app: `app/src/main/res/values/colors.xml`.
- Tela offline: `app/src/main/assets/offline.html`.
