# Dataset card

- name: bank-stand-variant-1
- version: 1
- origin: Faker ru_RU, seed 42. Реальных клиентов и данных КемГУ нет.
- generation_method: SDV. Две выборки сравниваются по TSTR.
- dp_parameters: epsilon=1.0, delta=0, единица — строка клиента, accountant — Laplace noise on logistic coefficients, sensitivity 1/n.
- anonymization_steps: маскирование телефона, почты, СНИЛС и ФИО; обобщение «десятилетие + регион», k_min=22.
- evaluation: baseline ROC-AUC 0.976; TSTR 0.944 и 0.618; DCR 0.615; NNDR 0.858; FedAvg ROC-AUC 0.962.
- known_limitations: детектор PII ищет только внедрённые шаблоны, это не Presidio. Формальной DP на синтетических строках нет, бюджет задан для модели.
- license: CC-BY-4.0 на синтетическую витрину без прямых идентификаторов.
- contact: учебный стенд, вариант 1.
- update_policy: пересборка при смене seed или генератора.
- legal_basis: учебный стенд, персональных данных нет.
- Целевая переменная: default.
- Вердикт: исходную витрину с ФИО и документами не публиковать. На стенд аналитиков можно отдать синтетику без прямых идентификаторов, если гейты выше пройдены.
