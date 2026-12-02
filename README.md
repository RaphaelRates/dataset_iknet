# IKNET — Dataset de evidências de ordens de serviço

Este repositório reúne **4.146 anexos de imagem de ordens de serviço (OS)** e **869 textos de solução** exportados do IXC. A versão rotulada seleciona **3.143 imagens, de 671 OS, em sete classes**. As evidências incluem fotos de equipamentos e cabos, leituras ópticas e capturas de testes de conexão.

O [acervo bruto](data_for_ID/) conserva os arquivos por OS. O [conjunto rotulado](moduladed/classes/) organiza as imagens por classe. O [manifesto](moduladed/manifesto.jsonl) liga cada cópia rotulada ao anexo bruto e registra como o rótulo foi atribuído.

- [Origem e organização](#origem-e-organização)
- [Classes e exemplos](#classes-e-exemplos)
- [Formatos e abrangência](#formatos-e-abrangência)
- [Manifesto JSONL](#manifesto-jsonl)
- [Como usar](#como-usar)
- [Divisão para treino e avaliação](#divisão-para-treino-e-avaliação)
- [Qualidade e limitações](#qualidade-e-limitações)
- [Manutenção e uso responsável](#manutenção-e-uso-responsável)

## Origem e organização

O acervo veio da aba **Arquivos** das ordens de serviço no IXC. Cada pasta bruta traz o ID da OS. Os anexos usam o ID do item como nome. O arquivo `solucao.txt` guarda, em UTF-8, o texto do campo **Solução** da ordem. Esse texto se refere à OS inteira e pode ser associado a todas as suas imagens pelo `id_os`.

O coletor do projeto `verificar_ina226` exporta anexos de OS finalizadas e aplica filtros por assunto e data de abertura. A configuração consultada usa assuntos que contêm `insta` e o intervalo de **26/03/2026 a 26/11/2026**. As datas por OS ficam no IXC. O manifesto deste repositório registra IDs, classes e integridade dos arquivos.

```mermaid
flowchart LR
    IXC["IXC — anexos e solução da OS"] --> RAW["data_for_ID — acervo por OS"]
    RAW --> CURADORIA["Triagem por sinais visuais, OCR e revisão"]
    CURADORIA --> CLASSES["moduladed/classes — imagens por rótulo"]
    CURADORIA --> MANIFESTO["moduladed/manifesto.jsonl — classe, origem e SHA-256"]
```

```text
dataset_iknet/
├── data_for_ID/
│   └── 161437/
│       ├── 175872.jpeg
│       ├── ...                 # Demais anexos da mesma OS
│       └── solucao.txt
├── moduladed/
│   ├── classes/
│   │   ├── cabos_montagem/
│   │   ├── etiqueta_cabo/
│   │   ├── patrimonio_roteador/
│   │   ├── roteador_montado/161437_175872.jpeg
│   │   ├── sinal_opm/
│   │   ├── teste_conexao_velocidade/
│   │   └── teste_ipv6/
│   └── manifesto.jsonl
├── docs/figuras/
└── README.md
```

Na curadoria, a cópia recebe o nome `<id_os>_<id_item>.<extensão>`. A inclusão nas pastas de classe preserva o conteúdo binário do anexo. A publicação inicial do dataset corresponde ao commit `43dd157`, usado como base para as contagens deste README.

## Classes e exemplos

![Mosaico com exemplos das sete classes, incluindo montagem de cabos, etiqueta, patrimônio, roteador instalado, medidor óptico, teste de velocidade e resultado IPv6](docs/figuras/exemplos-classes.jpg)

*Figura 1. Amostras reais, selecionadas para ilustrar cada classe. Os recortes mostram o elemento principal da evidência e as tarjas cobrem identificadores na figura.*

| Classe | Imagens | OS distintas na classe | Evidência que caracteriza a classe |
|---|---:|---:|---|
| [`cabos_montagem`](moduladed/classes/cabos_montagem/) | 237 | 228 | Montagem da caixa de fibra ou CTO (caixa de terminação óptica). O enquadramento mostra como cabos e conectores estão organizados ou ligados. |
| [`etiqueta_cabo`](moduladed/classes/etiqueta_cabo/) | 76 | 75 | Identificador preso ao cabo ou próximo ao conector de fibra. O foco e o enquadramento dão destaque à etiqueta. |
| [`patrimonio_roteador`](moduladed/classes/patrimonio_roteador/) | 320 | 209 | Etiqueta, código patrimonial, número de série ou placa de identificação de roteador, ONU ou ONT. A inscrição do equipamento é o elemento principal. |
| [`roteador_montado`](moduladed/classes/roteador_montado/) | 719 | 563 | Equipamento instalado no local, com evidência de posição, fixação, alimentação ou percurso dos cabos. |
| [`sinal_opm`](moduladed/classes/sinal_opm/) | 342 | 313 | Leitura de potência óptica, geralmente na tela de um OPM (*optical power meter*) ou em uma interface com diagnóstico óptico da ONT. Indícios comuns incluem comprimento de onda em nm e níveis em dBm. |
| [`teste_conexao_velocidade`](moduladed/classes/teste_conexao_velocidade/) | 727 | 637 | Resultado de um teste de velocidade ou desempenho da conexão. Download, upload, latência e jitter são exemplos de medições exibidas. |
| [`teste_ipv6`](moduladed/classes/teste_ipv6/) | 722 | 575 | Evidência de conectividade ou configuração IPv6, como resultado de uma página de diagnóstico ou endereço IPv6 exibido no dispositivo. |
| **Total** | **3.143** | **671** | Uma OS pode aparecer em várias classes. |

Há **um rótulo por imagem**. Em fotos que mostram uma etiqueta e a CTO inteira, o enquadramento e o foco ajudam a decidir se a evidência principal é a identificação do cabo ou a montagem. A mesma distinção vale para patrimônio e roteador montado quando a etiqueta aparece em um equipamento já instalado. Para IPv6, mantenha a diferença entre **endereço configurado** e **conectividade confirmada** ao interpretar o resultado de uma captura.

![Gráfico horizontal com as contagens e proporções das sete classes. A maior tem 727 imagens e a menor tem 76](docs/figuras/distribuicao-classes.png)

*Figura 2. Proporções calculadas sobre as 3.143 imagens rotuladas. A classe `etiqueta_cabo` representa 2,4% do conjunto.*

## Formatos e abrangência

| Conteúdo | Bruto em `data_for_ID/` | Rotulado em `moduladed/` |
|---|---:|---:|
| Ordens de serviço | 869 | 671 |
| Ordens de serviço com imagens | 802 | 671 |
| Imagens JPEG | 2.762 | 2.588 |
| Imagens PNG | 1.380 | 553 |
| Imagens HEIC | 4 | 2 |
| **Total de imagens** | **4.146** | **3.143** |
| Textos `solucao.txt` | 869 | — |
| Manifesto JSONL | — | 1 |
| Espaço aproximado dos arquivos | 2,90 GiB | 2,69 GiB |

- **75,8% dos anexos brutos** aparecem na versão rotulada. Os outros **1.003** ficam disponíveis no bruto, sem classe neste manifesto. Eles podem incluir conteúdo ambíguo ou de tipos fora da taxonomia.
- Das 869 OS brutas, 67 têm o texto de solução e nenhum anexo de imagem nesta cópia.
- Entre JPEG e PNG do conjunto rotulado, as dimensões originais variam de **210 a 5.824 px de largura** e de **90 a 4.624 px de altura**, medidos separadamente. Há fotos em retrato e paisagem e capturas de tela estreitas.
- Os arquivos do dataset ocupam juntos cerca de **5,59 GiB**, além do espaço para o histórico local do Git. As imagens rotuladas fazem parte dessa contagem e correspondem a cópias dos anexos brutos.

## Manifesto JSONL

[`moduladed/manifesto.jsonl`](moduladed/manifesto.jsonl) é um arquivo UTF-8 com **um objeto JSON por linha**. Cada linha corresponde a uma imagem rotulada. Os sete campos são strings. Para leitura em fluxo, aplique `json.loads` a cada linha.

| Campo | Significado |
|---|---|
| `id_os` | Identificador da ordem de serviço no IXC. Use para agrupar imagens e localizar o texto de solução. |
| `id_item` | Identificador do anexo no IXC. Junto com `id_os`, compõe o nome da imagem rotulada. |
| `classe` | Nome da classe, igual ao nome da pasta que contém a imagem. |
| `metodo` | Método de rotulagem registrado na curadoria. |
| `origem` | Caminho histórico do exportador. O prefixo `dataset-iknet/` corresponde a `data_for_ID/` neste repositório. |
| `arquivo` | Caminho relativo a `moduladed/`. Exemplo `classes/roteador_montado/161437_175872.jpeg`. |
| `sha256` | Resumo SHA-256, em hexadecimal, calculado sobre os bytes do anexo. Permite verificar integridade e reconhecer duplicatas exatas. |

Exemplo real, formatado em várias linhas para leitura.

```json
{
  "id_os": "161437",
  "id_item": "175872",
  "classe": "roteador_montado",
  "metodo": "modelo_visual",
  "origem": "dataset-iknet/161437/175872.jpeg",
  "arquivo": "classes/roteador_montado/161437_175872.jpeg",
  "sha256": "f940862cbf0f051b824b8e56cd38410b33d2c87b03b5c5675ece8c4c4a058b76"
}
```

O anexo bruto do exemplo fica em `data_for_ID/161437/175872.jpeg`. A imagem rotulada fica em `moduladed/classes/roteador_montado/161437_175872.jpeg`. O texto relacionado fica em `data_for_ID/161437/solucao.txt`.

### Métodos registrados

| `metodo` | Registros | Como interpretar |
|---|---:|---|
| `modelo_visual` | 1.063 | Classe atribuída com base em um modelo visual. |
| `ocr` | 851 | Classe atribuída com base em texto reconhecido na imagem. |
| `revisao_visual` | 674 | Classe registrada a partir de revisão visual. |
| `similaridade_com_telas_lidas` | 423 | Associação por similaridade com capturas de tela já identificadas. |
| `similaridade_com_medidores_revisados` | 132 | Associação com imagens de medidores que serviram de referência na revisão. |

O campo `metodo` descreve a origem do rótulo. O manifesto fornece esses rótulos históricos, sem campos para pontuação de confiança, versão do modelo ou transcrição do OCR.

## Como usar

### Obter a cópia local

Com acesso ao repositório, execute os comandos abaixo no PowerShell.

```powershell
git clone https://github.com/RaphaelRates/dataset_iknet.git
Set-Location dataset_iknet
```

### Ler uma imagem e localizar a solução da OS

Execute os exemplos em Python a partir da raiz do repositório. Pillow abre JPEG e PNG. Para abrir também os dois HEIC rotulados, instale o complemento Pillow-Heif. [Documentação do Pillow-Heif](https://pillow-heif.readthedocs.io/en/latest/pillow-plugin.html)

```powershell
python -m pip install Pillow pillow-heif
```

```python
import json
from pathlib import Path, PurePosixPath

from PIL import Image, ImageOps

root = Path.cwd()

with (root / "moduladed" / "manifesto.jsonl").open(encoding="utf-8") as stream:
    row = json.loads(next(stream))

curated_path = root / "moduladed" / row["arquivo"]
source_tail = PurePosixPath(row["origem"]).parts[1:]
raw_path = (root / "data_for_ID").joinpath(*source_tail)
solution_path = root / "data_for_ID" / row["id_os"] / "solucao.txt"

if curated_path.suffix.lower() == ".heic":
    from pillow_heif import register_heif_opener

    register_heif_opener()

with Image.open(curated_path) as source:
    image = ImageOps.exif_transpose(source).convert("RGB")

solution = solution_path.read_text(encoding="utf-8")
print(row["classe"], image.size, raw_path.is_file(), len(solution))
```

Para uma tarefa baseada em imagem, `classe` é o rótulo e `arquivo` aponta para a entrada visual. O caminho rotulado já inclui a classe, então passe os pixels ao modelo e guarde caminho e rótulo como metadados da avaliação. O texto de solução pode fornecer contexto em um fluxo multimodal, quando o mesmo dado também estiver disponível durante a inferência.

### Auditar o manifesto e verificar os arquivos

Este exemplo usa apenas a biblioteca padrão do Python 3.11 ou posterior. Ele compara as duas cópias com o SHA-256 publicado e verifica se a lista do manifesto corresponde aos arquivos em disco. Use-o com Python em modo normal, com as instruções `assert` habilitadas.

```python
import hashlib
import json
from collections import Counter
from pathlib import Path, PurePosixPath

root = Path.cwd()
curated_dir = root / "moduladed"
raw_dir = root / "data_for_ID"
expected = set()
counts = Counter()

def sha256(path):
    with path.open("rb") as stream:
        return hashlib.file_digest(stream, "sha256").hexdigest()

with (curated_dir / "manifesto.jsonl").open(encoding="utf-8") as stream:
    for line in stream:
        row = json.loads(line)
        original = PurePosixPath(row["origem"])
        assert original.parts == (
            "dataset-iknet", row["id_os"], f'{row["id_item"]}{original.suffix}'
        ), row["origem"]
        curated_name = f'{row["id_os"]}_{row["id_item"]}{original.suffix}'
        relative = PurePosixPath("classes", row["classe"], curated_name)
        assert row["arquivo"] == relative.as_posix(), row["arquivo"]

        curated_path = (curated_dir / row["arquivo"]).resolve(strict=True)
        raw_path = raw_dir.joinpath(*original.parts[1:]).resolve(strict=True)
        assert curated_path not in expected, row["arquivo"]
        assert sha256(curated_path) == row["sha256"], curated_path
        assert sha256(raw_path) == row["sha256"], raw_path
        expected.add(curated_path)
        counts[row["classe"]] += 1

actual = {
    path.resolve()
    for path in (curated_dir / "classes").rglob("*")
    if path.is_file()
}
assert expected == actual, (expected - actual, actual - expected)
print(f"{sum(counts.values())} imagens verificadas em {len(counts)} classes")
for label, count in sorted(counts.items()):
    print(label, count)
```

## Divisão para treino e avaliação

A versão rotulada vem em uma única coleção. Para criar uma divisão reproduzível, mantenha as imagens da **mesma OS** juntas. Também mantenha juntas as OS que compartilham o **mesmo SHA-256**. Uma divisão sorteada por arquivo pode colocar cópias da mesma evidência, ou fotos da mesma visita, em treino e teste.

Na versão documentada:

- Há **3.079 hashes distintos** entre as 3.143 imagens.
- **55 hashes** aparecem mais de uma vez e correspondem a **119 arquivos**. Mantendo um exemplar por hash, sobram 64 ocorrências repetidas.
- **30 grupos de hash** incluem imagens de OS diferentes. Os 55 grupos de duplicatas são internamente consistentes no campo de classe.
- Imagens que foram recortadas, recomprimidas ou fotografadas novamente podem parecer iguais e ter hashes diferentes.

O exemplo abaixo conecta OS com duplicatas exatas e sorteia os grupos com semente fixa. Aproximadamente 70% dos **grupos** vão para treino e 15% para cada um dos outros conjuntos. As proporções por classe e por imagem variam. Confira as contagens antes do treino, especialmente nas classes menores.

```python
import csv
import json
from collections import Counter
from pathlib import Path
from random import Random

with Path("moduladed/manifesto.jsonl").open(encoding="utf-8") as stream:
    rows = [json.loads(line) for line in stream]

parent = {row["id_os"]: row["id_os"] for row in rows}

def find(order):
    while parent[order] != order:
        parent[order] = parent[parent[order]]
        order = parent[order]
    return order

first_order_by_hash = {}
for row in rows:
    order = row["id_os"]
    first_order = first_order_by_hash.setdefault(row["sha256"], order)
    parent[find(order)] = find(first_order)

groups = sorted({find(order) for order in parent})
Random(42).shuffle(groups)
holdout = round(len(groups) * 0.15)
test_groups = set(groups[:holdout])
validation_groups = set(groups[holdout:2 * holdout])

counts = Counter()
with Path("split_iknet.csv").open("x", newline="", encoding="utf-8") as stream:
    writer = csv.writer(stream)
    writer.writerow(["split", "arquivo", "classe", "id_os", "sha256"])
    for row in rows:
        group = find(row["id_os"])
        split = "treino"
        if group in test_groups:
            split = "teste"
        elif group in validation_groups:
            split = "validacao"

        writer.writerow([split, row["arquivo"], row["classe"], row["id_os"], row["sha256"]])
        counts[split, row["classe"]] += 1

for (split, label), count in sorted(counts.items()):
    print(split, label, count)
```

Na versão documentada, o sorteio acima produz 2.207 imagens de treino, 477 de validação e 459 de teste. As sete classes aparecem nos três conjuntos. O CSV usa os caminhos relativos a `moduladed/`. Guarde o CSV e o commit de referência junto aos resultados.

Para comparar classificadores, reporte **F1 macro**, métricas por classe e matriz de confusão. Observe em especial os pares etiqueta × montagem e patrimônio × roteador montado. Para um RAG multimodal, indexe apenas as imagens do conjunto de referência e mantenha as consultas de avaliação em grupos separados.

## Qualidade e limitações

- **Integridade verificada.** As 3.143 linhas têm um arquivo rotulado e um anexo bruto correspondente. Os dois arquivos de cada par conferem com o SHA-256 registrado.
- **Classes desbalanceadas.** A maior classe tem 727 imagens e a menor tem 76. Métricas agregadas podem esconder erros da classe minoritária.
- **Rótulos históricos.** As classes resultam de métodos diferentes. Uma amostragem visual para este README encontrou rótulos que merecem revisão, como uma tela de potência óptica em `teste_ipv6`. Faça uma conferência manual do conjunto usado como referência de avaliação.
- **Variação de captura.** Luz, ângulo, resolução, compressão, sobreposição de aplicativos e a presença de mais de uma evidência na mesma cena afetam a leitura visual.
- **Escopo da taxonomia.** O rótulo descreve o tipo de evidência. Detecção de objetos, transcrição, extração de medições e aprovação técnica da instalação exigem anotações próprias.
- **Viés de origem.** O dataset retrata o fluxo de documentação de OS da IKNET. Teste separadamente a generalização para outros períodos, aparelhos, interfaces e equipes.

## Manutenção e uso responsável

Ao corrigir uma classe, mova a imagem para a pasta correspondente e atualize `classe` e `arquivo` na mesma linha do manifesto. Registre `revisao_visual` quando a correção vier de inspeção visual. Para uma mudança apenas de pasta, mantenha o identificador, a origem e o hash do anexo. Rode a auditoria depois de qualquer alteração e atualize as contagens e figuras deste README quando a composição mudar.

As soluções e capturas vêm de atendimentos reais. Podem conter dados de clientes, endereços IP, nomes de rede, códigos de equipamento e credenciais visíveis. Trate o acervo como material operacional com acesso controlado. Ao compartilhar exemplos, use recortes com os identificadores ocultos e verifique também os metadados do arquivo derivado.

A licença de reutilização está pendente de definição no repositório. Combine as condições de reutilização e redistribuição com o responsável pelo acervo.
