# Story Point Distribution Entropy

Analyze how evenly Agile teams size their work by computing the story point distribution entropy per team, visualizing distributions, and surfacing effective categories.

## Why entropy?

If a team spreads work across multiple story point sizes (e.g., 1, 2, 3, 5, 8), its distribution is more uniform → higher entropy → more effective categories. If a team clusters on one or two sizes, entropy drops.

## Output

| Team        | Distribution Entropy | Effective Categories |
|-------------|----------------------|----------------------|
| Jaguar      | 1.60                 | 3.03                 |
| Fishing Cat | 1.55                 | 2.93                 |
| Tiger       | 1.55                 | 2.92                 |
| Leopard     | 1.46                 | 2.75                 |
| Lion        | 1.44                 | 2.71                 |
| Ocelot      | 1.42                 | 2.68                 |
| Puma        | 1.24                 | 2.37                 |
| El Gato     | 0.86                 | 1.82                 |

- **Higher entropy** → more balanced estimation across sizes.  
- **Lower entropy** → skewed toward one or two sizes; consider refinement/decomposition practices.

View the [Distribution Entropy Notebook](Distribution_Entropy.ipynb) for full details.

## Interpreting results

- **Most Balanced Team**: Highest entropy → broad use of story point sizes.
- **Most Skewed Team**: Lowest entropy → clustering on one or two sizes; consider:
  - Better backlog refinement (INVEST),
  - Breaking down 8-point items,
  - Avoiding habitual mid-range picks (3 or 5) without decomposition.