# Guia de Compilação e Empacotamento macOS da Forja

Este documento contém os comandos exatos de terminal para compilar localmente em um Mac ou pelo GitHub Actions, baixar os pacotes individuais e juntar tudo no `.zip` consolidado da suíte.

---

## 1. Compilação Local em um Mac (Terminal do macOS)

Se você estiver em um Mac com o Xcode Command Line Tools e CMake/Ninja instalados:

```bash
# 1. Instalar ferramentas se necessário (via Homebrew)
brew install cmake ninja

# 2. Na raiz do repositório, configurar o build universal (arm64 + x86_64)
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64" \
  -DCMAKE_OSX_DEPLOYMENT_TARGET=11.0 \
  -DFORJA_LTO=OFF \
  -DFORJA_STANDALONE=OFF
```

### Comandos para compilar por grupo/família:

*(Com `-G Ninja`, informe os alvos via `--target` na raiz `build`.)*

```bash
# Minis (Canivete, Minidrum, Minisat)
cmake --build build --target Canivete_VST3 Minidrum_VST3 Minisat_VST3 --parallel

# Drumforge
cmake --build build --target Drumforge_VST3 --parallel

# ForjaRack
cmake --build build --target Forjarack_VST3 --parallel

# TRACO
cmake --build build --target Traco_VST3 --parallel

# Famílias Airwindows:
cmake --build build --target Chime_VST3 Crick_VST3 Deluxe_VST3 Gabinete_VST3 Lobo_VST3 Ponta_VST3 --parallel
cmake --build build --target Dique_VST3 Escoria_VST3 Malho_VST3 Muralha_VST3 Prensa_VST3 Tempera_VST3 --parallel
cmake --build build --target Cinzel_VST3 Lima_VST3 Torno_VST3 --parallel
cmake --build build --target Granalha_VST3 --parallel
cmake --build build --target Cera_VST3 Corpo_VST3 Impeto_VST3 Lixa_VST3 Mel_VST3 Rebarba_VST3 --parallel
cmake --build build --target Brasa_VST3 --parallel
cmake --build build --target Eco_VST3 Folego_VST3 Repique_VST3 Salao_VST3 --parallel
cmake --build build --target Bigorna_VST3 Cadinho_VST3 --parallel
cmake --build build --target Laminador_VST3 Oxido_VST3 --parallel
```

---

## 2. Compilar no GitHub Actions (Sem precisar de Mac físico)

Você pode disparar no terminal local via tags `vmac-<alvo>` (que rodam apenas o macOS, sem tocar em Windows ou Linux):

```bash
# Exemplo para compilar a família Dynamics no Mac:
git tag -a vmac-airwindows-dynamics -m "Build Mac Dynamics"
git push origin vmac-airwindows-dynamics

# Exemplo para compilar o TRACO:
git tag -a vmac-traco -m "Build Mac Traco"
git push origin vmac-traco

# Exemplo para compilar o EQ:
git tag -a vmac-airwindows-eq -m "Build Mac Eq"
git push origin vmac-airwindows-eq
```

*Ou diretamente pela aba **Actions** no GitHub, selecionando **Build macOS Plugins** e escolhendo o produto no menu suspenso.*

---

## 3. Script para Juntar Todos no Pacote Final da Suíte

Quando você tiver os arquivos `.vst3` (ou os `.zip` baixados):

### No macOS ou Linux:
```bash
# Cria a pasta de montagem
mkdir -p suite_macos/VST3

# Copia todos os .vst3 que foram compilados/baixados para dentro de suite_macos/VST3/
# Exemplo se você descompactou os zips em uma pasta 'downloads':
find downloads -type d -name "*.vst3" -exec cp -R {} suite_macos/VST3/ \;

# Adiciona o arquivo de instruções
cp docs/instalar/INSTALAR-MACOS.txt suite_macos/LEIA-ME.txt

# Gera o ZIP consolidado da suíte
cd suite_macos
zip -qry "../Forja-v0.6.4-macos-universal.zip" .
cd ..

echo "Pronto! Arquivo Forja-v0.6.4-macos-universal.zip criado."
```

### No Windows (PowerShell):
```powershell
# Cria a pasta de montagem
New-Item -ItemType Directory -Force -Path "suite_macos\VST3"

# Copia as pastas .vst3 baixadas para suite_macos\VST3
Get-ChildItem -Path "downloads" -Recurse -Directory -Filter "*.vst3" | ForEach-Object {
    Copy-Item -Path $_.FullName -Destination "suite_macos\VST3" -Recurse -Force
}

# Copia o LEIA-ME
Copy-Item "docs\instalar\INSTALAR-MACOS.txt" -Destination "suite_macos\LEIA-ME.txt"

# Compacta tudo no ZIP final
Compress-Archive -Path "suite_macos\*" -DestinationPath "Forja-v0.6.4-macos-universal.zip" -Force

Write-Host "Pronto! Forja-v0.6.4-macos-universal.zip gerado com sucesso."
```

---

## 4. Subir o ZIP na Release

1. Acesse o repositório no GitHub: `https://github.com/pablito331/forja-suite/releases/tag/v0.6.4`
2. Clique no ícone de lápis / **Edit release**.
3. Arraste o arquivo `Forja-v0.6.4-macos-universal.zip` para a área de anexos.
4. Clique em **Update release**.
