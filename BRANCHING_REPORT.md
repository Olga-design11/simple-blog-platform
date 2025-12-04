# Branching Report

## Merge Statistics
- Total number of merges: 5
- Fast-forward merges: 1
- 3-way merges: 3
- Merges with conflicts: 1

## Branch History
*   fa70aec Merge documentation branch
|\  
| * a6d347d Update documentation
|/  
*   eda6500 Merge branch 'feature/header-update' Merge feature/header-update with conflict resolution
|\  
| * 687c7ee Update header to v2.0
* | 5f8d899 Customize blog title
|/  
* 396c749 Add comments section
| * 2b57fd5 Improve design and add navigation
|/  
* 28efa2d Add posts page and functionality
* 7a03afd Initial project setup

## Lessons Learned
1. Fast-forward merges возможны только когда нет расхождений в истории
2. 3-way merge создает отдельный коммит слияния, что полезно для отслеживания истории
3. Конфликты возникают при изменении одних и тех же строк в разных ветках, требуя ручного разрешения
4. Стратегия feature-branch workflow позволяет безопасно разрабатывать параллельно
