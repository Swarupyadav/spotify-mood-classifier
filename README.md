Music Mood Classifier

Classified 114K+ Spotify songs into 4 moods (Happy, Sad, Hype, Chill)
using audio features and a Random Forest model.

**Accuracy: ~XX%**

### Problem
Can we predict a song's mood purely from its audio DNA?

### Approach
- Engineered mood labels using valence + energy thresholds
- EDA across 6 audio features
- Compared 3 ML models → Random Forest best

### Key Finding
Valence + Energy alone explain ~80% of mood — tempo matters less than expected.
