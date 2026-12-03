# Sorting Algorithms Benchmarked

A group benchmark of Bubble Sort, Merge Sort, Shell Sort, and Heap Sort. We validated the sorted outputs, counted comparisons across different input sizes and arrangements, and related the observed growth to algorithm complexity.

## What the benchmark shows

On the saved **100,000-element** run, Merge Sort recorded **1,536,357** comparisons while the notebook's Bubble Sort counter recorded **9,937,900,620**. In the Shell versus Heap comparison, Heap recorded **3,019,134** and Shell **4,343,611**. These are operation counts from the notebook, not elapsed times or universal rankings. The notebook also profiles Shell Sort by gap size to show how its work changes as the input becomes more ordered.

## Run it

1. Open [sorting-benchmarks.ipynb](sorting-benchmarks.ipynb) in Jupyter.
2. Install the notebook dependencies with `python -m pip install jupyterlab numpy pandas matplotlib`.
3. Start with the correctness tests and smaller benchmarks. The dedicated 100,000-element Bubble Sort cell is a long run. You can read the saved result or skip that cell on a quick walkthrough.

## Presentation

The [benchmark slides](sorting-benchmark-slides.pdf) walk through the results, input-order effects, and my individual study of in-place sorting. The PDF is a compact viewing copy of the final 20-slide deck.
