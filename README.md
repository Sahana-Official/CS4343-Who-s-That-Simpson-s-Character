# Deep-Learning-Final-Project

## Test-Set Results

The six frozen fine-tuning configurations were evaluated on the same held-out test split (3,910 images across 20 characters). The test set was not used to tune the models.

| Training data | Augmentation | Test accuracy | Avg. per-character recall | Macro F1 | Test loss |
|---|---:|---:|---:|---:|---:|
| 25 images/character | No | 77.60% | 79.09% | 76.10% | 1.388 |
| 25 images/character | Yes | 82.56% | 84.11% | 81.03% | 1.219 |
| 50 images/character | No | 87.29% | 87.93% | 85.79% | 1.062 |
| 50 images/character | Yes | 90.05% | 90.70% | 88.68% | 0.974 |
| Full training set | No | 97.39% | 96.78% | 97.11% | 0.688 |
| Full training set | Yes | 98.16% | 97.78% | 97.89% | 0.649 |

Augmentation improved the measured test metrics at all three training sizes.
The accuracy gain was largest with 25 images per character (+ 4.96 percentage points) and smallest with the full training set (+ 0.77 points).

**Limitations:** Results are from one random seed, so they do not measure seed-to-seed variability. The augmented runs used the original training images plus one augmented copy of each, so this comparison reflects the project's full augmentation setup, not transformations in isolation. Model selection was based on validation results, not test results.

See [`test_summary.csv`](testing/test_results/test_summary.csv),
[`test_per_class_metrics.csv`](testing/test_results/test_per_class_metrics.csv),
and the [per-character recall plot](testing/test_results/test_per_character_recall_full_aug.png).