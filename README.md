# Spotify_Data_Analysis
🎵 Spotify Music Analysis (500K+ Tracks)

A comprehensive analysis of Spotify’s music catalog to understand what makes songs popular, how music has evolved over time, and how audio features relate to genres, artists, and trends.

⭐ 1. Project Overview

This project analyzes 500,000+ Spotify tracks with the goal of uncovering patterns in:

Popularity

Audio features

Artist behavior

Genre evolution

Long-term music trends

It integrates track-level and artist-level data and uses statistical + visual analysis to generate actionable insights.

⭐ 2. Data Preparation
✔ Cleaning

Parsed release dates

Removed invalid/future dates

Extracted year, month, decade

✔ Artist Metadata

Extracted main artist + main_artist_id

Merged with artists.csv (followers, genres, artist popularity)

✔ Genre Engineering

Extracted Spotify genres

Created feature-based custom genres

Mapped Spotify genres → 10 macro genres

Filled missing genres using custom genre

✔ Outlier Treatment

Used boxplots, histograms, IQR

Capped outliers (winsorization) → df_capped

⭐ 3. Statistical & Correlation Analysis

Descriptive stats (mean, median, variance, skew, kurtosis)

Normality tests → most features non-normal

Heatmap + df.corr()

Jointplots for key audio relationships

Key Findings:

Energy ↔ loudness strongly correlated

Danceability ↔ valence positively correlated

Popularity drops with instrumentalness & speechiness

Tempo shows weak correlations

⭐ 4. Trend Analysis
✔ Popularity Trends

Post-2010 surge due to streaming platforms

✔ Feature Trends

Energy, loudness, danceability ↑

Acousticness ↓

Tempo stable

✔ Artist Trends

Some artists release consistently each year

Others show one-time spikes

✔ Genre Trends

Pop & Dance/Electronic dominate modern music

Acoustic & instrumental genres declining

⭐ 5. Genre Flow Analysis (Sankey)

Mapped:
Custom Genre → Spotify Macro Genre

Revealed:

Custom Pop → Spotify Pop

Rap/Hip-Hop → Spotify Hip-Hop

Acoustic → spread across multiple genres

Misc → highly mixed

⭐ 6. Insights & Recommendations
For Artists

Consistency increases visibility

High-energy, danceable tracks likely to perform better

For Producers

Target BPM 110–130

Use louder, energetic mixes

For Spotify / Curators

Use feature clustering for playlist personalization

For Content Creators

Ideal playlists:

Workout (energy + tempo)

Chill (acoustic + valence)

Party (danceability)

⭐ 7. Tools Used

Python (Pandas, NumPy)

Seaborn / Matplotlib

Plotly Express

Scipy

Jupyter / Colab

⭐ 8. Conclusion

This project delivers a clear view of how modern music works—from audio features and genre behavior to long-term industry trends. The insights can guide artists, producers, playlist curators, and music platforms in creating more engaging musical experiences.
