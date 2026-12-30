# Liro Beat Guitarra Lite — etapa 1 (versão de desenvolvimento)

## Compilar
Windows (Visual Studio 2022 + CMake) ou macOS (Xcode):
    cmake -B build
    cmake --build build --config Release
VST3: build/LiroBeat_artefacts/Release/VST3 -> copiar para C:\Program Files\Common Files\VST3
Sem instalar nada: enviar o projecto para o GitHub; o workflow "build" produz os binários Windows e macOS.

## Samples (só com licença para os usar)
Documentos/LiroBeat/Samples/Layer1, Layer2, Layer3
Nome: nota_velocidadeMaxima_roundRobin.wav (ex.: 52_127_1.wav). Reiniciar o plugin após copiar.
Sem samples, toca uma corda sintetizada (provisória, não é som de guitarra gravada).

## Controlos
Knobs: arrastar na vertical. Efeitos: clique liga/desliga, arrastar ajusta. Pontos das layers: liga/desliga.
Pesquisa: escrever e premir Enter.

## Por fazer
Favoritos, pan por layer, articulações, AAX (exige SDK da Avid), estados dinâmicos da curva EQ e da lista,
testes separados de MIDI/efeitos/samples, estrutura de ficheiros completa, restante documentação.
Os Modos de Guitarra ajustam apenas o brilho da layer 1.
