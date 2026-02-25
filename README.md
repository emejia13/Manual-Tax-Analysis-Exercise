Vehicle Transmission "Manual Tax" Analysis
Analyzed the price discrepancy between manual and automatic transmissions for modern enthusiast cars (2010–2023) using Python and the Craigslist used vehicle dataset.

Key Questions
Does a "Manual Tax" exist? Do manual cars command a significant price premium over identical automatic models?

Is the premium universal? Does the price gap fluctuate based on the specific car model and its "enthusiast" identity?

Tools & Methods
Python (pandas, matplotlib, seaborn): Data cleaning, filtering, and multi-variable visualization.

Large Scale Data Handling: Mounted Google Drive to Google Colab to process 42,000+ rows of raw data.

Data Integrity: Filtered for "Clean" titles and 2010+ model years to remove "Classic Car" and "Salvage" price outliers.

Key Findings
The "Enthusiast Premium": The Ford Mustang showed the highest "Manual Tax" (~$6,000), likely due to manual gearboxes being concentrated in higher-performance trims (GT).

Identity Matters: The Subaru WRX maintained a clear manual premium (~$2,800), aligning with its rally-inspired enthusiast market.

The Pattern Break: The Nissan 370z showed nearly zero price difference ( <$100), suggesting that for dedicated sports cars, the base value remains high regardless of the transmission.
