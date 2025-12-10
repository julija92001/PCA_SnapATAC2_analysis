# PCA_SnapATAC2_analysis
В данном проекте проводится сравнение двух методов снижения размерности PCA и SnapATAC2. Цель — определить оптимальный метод для анализа scRNA-seq данных.

Проект представляет собой сравнение двух методов создания эмбедингов для анализа данных scRNA-seq:
- Классический линейный PCA + Harmony
- Современный нелинейный SnapATAC2 + Harmony

Анализ оценивает методы по трём ключевым критериям:
1. Сохранение биологической информации
2. Эффективность устранения batch effect
3. Вычислительная эффективность


[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1yGESQCPpr_LKaVLMAsnbLYE1NT8O4uJy#scrollTo=Qlwzu52qbNvD)



- Язык программирования: Python
- Основные библиотеки: 
  - SnapATAC2
  - Harmony (harmonypy)
  - Scanpy
  - scikit-learn
  - pandas, numpy, matplotlib, seaborn
- Среда выполнения: Jupyter Notebook / Google Colab


