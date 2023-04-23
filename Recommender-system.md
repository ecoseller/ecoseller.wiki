# Recommender system

## Prediction pipeline

Prediction pipeline wraps the main functionality of the Recommender system: it provides recommendations. The goal of this component is to order, select and return desired number of product variants.

It does so in four steps.

### Retrieval

There might be a very large number of product variants in the eshop's catalog in order to select the best candidates by more complicated algorithms in reasonable time.

This problem is solved by selecting a small subset of product variants based on a simple criterion. This is done by performing an ordered `SQL` query on all the product variants with a `LIMIT` clause.

### Filtering

### Scoring

### Ordering

## Prediction models

### Level 0 (Owner's selection)

### Level 1 (Popularity-based)