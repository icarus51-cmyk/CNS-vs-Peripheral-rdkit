# CNS-vs-Peripheral-rdkit
### Summary & Key Takeaway
* **Physicochemical Baseline:** Simple passive-diffusion rules (`MW`, `LogP`, and `TPSA`) provide a useful first-pass filter for separating central nervous system (CNS) drugs from peripheral drugs.
* **The Levodopa Exception (`LAT1`):** Levodopa (CID 6047) fails standard passive blood-brain barrier (BBB) cutoffs because of its high polarity (`TPSA`), yet it acts in the CNS. Rather than being a flaw in the script, this highlights a biological exception: Levodopa crosses the BBB via carrier-mediated active transport (**L-type amino acid transporter 1 / `LAT1`**), showing why physicochemical rules must always be interpreted alongside transporter biology.
