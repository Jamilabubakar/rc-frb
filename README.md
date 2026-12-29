# RC-FRB: residual-corrected forward-reflected-backward splitting

This is a code to reproduce the numerical results for the residual-corrected forward-reflected-backward splitting method.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jamilabubakar/rc-frb/blob/main/RCFRB_reproduce.ipynb)

The notebook `RCFRB_reproduce.ipynb` regenerates the numbers, tables and figures in Sections 4 and 5 of *Residual-Corrected Forward-Reflected-Backward Splitting: Enlarging the Effective Stepsize Without Changing the Resolvent*. It compares RC-FRB with the forward-reflected-backward method (FRB).

## Run it on Google Colab

1. Click the **Open In Colab** badge above. You need a Google account.
2. Choose **Runtime → Run all**. If Colab warns that the notebook was not authored by Google, choose **Run anyway**.
3. Wait about 10 to 20 minutes on the standard CPU runtime. No GPU is needed.
4. The last cell downloads all the results as `rcfrb_results.zip`.

For a quick check of about two minutes, set `QUICK = True` in the settings cell. The numbers from that short run do **not** match the paper.

## What it produces

| Output | Where it appears |
|---|---|
| `Fig1` (`.eps`, `.pdf`, `.tif`) | Figure 1, Section 4.1: residual histories |
| `Fig2` (`.eps`, `.pdf`, `.tif`) | Figure 2, Section 4.2: iterations against the stepsize |
| `table1_rows.tex` | Table 1, Section 4.2: iterations against the problem size |
| `Fig3` (`.eps`, `.pdf`, `.tif`) | Figure 3, Section 5: the three applications |
| `table2_rows.tex` | Table 2, Section 5.1: 3-D convection–diffusion–reaction |
| `numbers_in_text.txt` | Numbers quoted in Sections 4 and 5 |
| `environment.txt` | Python and library versions, and the CPU used |
| `*.json` | Raw results |

The three applications are a 3-D convection–diffusion–reaction problem, a Nash–Cournot equilibrium and a bilinear matrix game.

## Reproducibility

The random seeds are fixed, so iteration counts should agree between machines, up to rare differences of an iteration or two across library versions. The times in seconds in Table 2 and Figure 3(a) depend on the machine.

## Run it on your own computer

You need Python 3 with Jupyter, NumPy, SciPy, Matplotlib and Pillow:

```
pip install jupyter numpy scipy matplotlib pillow
jupyter notebook RCFRB_reproduce.ipynb
```

The results are written to the folder `rcfrb_results`.

## License

MIT. See [LICENSE](LICENSE).
