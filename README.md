Наборы данных, подготовленные в рамках проекта № 25-21-00756 «Разработка ресурсоэффективных методов дообучения больших нейросетевых моделей для задач обработки естественного языка и мультимодальных приложений на основе анализа значимости архитектурных компонентов», поддержанного Российским научным фондом.

## О репозитории

В связи с лицензионными ограничениями исходных новостных корпусов (*Gazeta*, *MLSUM*, *XL-Sum*), **в репозитории содержатся только производные аннотации (`bad_summary_tr`, `bad_summary_llm`) и идентификаторы**. Исходные тексты статей удалены и заменены на `id` или `url`. Для получения полных текстов необходимо самостоятельно загрузить оригинальные датасеты и объединить их по ключам маппинга.

## Структура репозитория

```text
.
├── argumentation/
│   ├── data.json                  # Базовый датасет (Фищева и др., 2023)
│   └── data_expanded.json         # Расширенный датасет по аргументации
├── question-answering/
│   └── data_expanded.json         # Выборка на базе MuSeRC (200 примеров с расширенными данными)
└── summarization/
    ├── xlsum/                     # Ключ маппинга: id
    │   ├── train/data_expanded.json
    │   ├── validation/data_expanded.json
    │   └── test/data_expanded.json
    ├── mlsum/                     # Ключ маппинга: url
    │   ├── train/data_expanded.json
    │   ├── validation/data_expanded.json
    │   └── test/data_expanded.json
    └── gazeta/                    # Ключ маппинга: url
        ├── train/data_expanded.json
        ├── validation/data_expanded.json
        └── test/data_expanded.json
```

## Правила маппинга ID (для `summarization`)

Для восстановления полных текстов загрузите оригинальные сплиты с Hugging Face и сопоставьте записи по следующим ключам:

* **`xlsum`** (`csebuetnlp/xlsum`, конфигурация `russian`) по полю **`id`**
* **`mlsum`** (`reciTAL/mlsum`, конфигурация `ru`) по полю **`url`**
* **`gazeta`** (`IlyaGusev/gazeta`) по полю **`url`**

## Используемые источники и цитирование

При использовании данных ссылайтесь на нашу работу и оригинальные корпуса:

### Аргументация (`argumentation/data.json`)
* Фищева И. Н., Пескишева Т. А., Головизнина В. С., Котельников Е. В. *Метод классификации аспектов аргументации в русскоязычных текстах* // Программные системы: теория и приложения. — 2023. — Т. 14, № 4. — С. 25–45. — DOI: [10.25209/2079-3316-2023-14-4-25-45](https://doi.org) | [Math-Net.Ru](https://mathnet.ru)

### Вопросно-ответная задача (`question-answering/`)
* **MuSeRC**: Fenogenova A., Mikhailov V., Shevelev D. *Read and Reason with MuSeRC and RuCoS: Datasets for Machine Reading Comprehension for Russian* // Proceedings of the 28th International Conference on Computational Linguistics (COLING 2020). — 2020. — P. 6481–6497. — [ACL Anthology](https://aclanthology.org)

### Автоматическое реферирование (`summarization/`)
* **XL-Sum**: Hasan T. et al. *XL-Sum: Large-Scale Multilingual Abstractive Summarization for 44 Languages* // Findings of ACL-IJCNLP 2021. — 2021. — P. 4693–4703. — [ACL Anthology](https://aclanthology.org) | [Hugging Face](https://huggingface.co)
* **MLSUM**: Scialom T. et al. *MLSUM: The Multilingual Summarization Corpus* // Proceedings of EMNLP 2020. — 2020. — [ACL Anthology](https://aclanthology.org) | [Hugging Face](https://huggingface.co)
* **Gazeta**: Gusev I. *Dataset for Automatic Summarization of Russian News* // Artificial Intelligence and Natural Language (AINL 2020). — Springer, 2020. — P. 122–134. — DOI: [10.1007/978-3-030-59082-6_9](https://doi.org) | [Hugging Face](https://huggingface.co)

## Лицензирование

* **Производные аннотации и расширенные поля**: распространяются в некоммерческих исследовательских целях по лицензии **CC BY-NC 4.0**.
* **Исходные тексты**: права принадлежат правообладателям оригинальных корпусов и изданий; используются в соответствии с их лицензиями при самостоятельной загрузке пользователем.
