# Simple_search_engine
This is a simple search engine notebook for a transportation company. This engine answer customer questions via semantic search and keyword search.

### required libraries
1. numpy
2. gensim
3. chromadb

### how to run
After installing the necessary libraries then run the notebook on VScode, Jupiter Notebook etc.

### result
| Question | Expected FAQ | Semantic top result | Keyword top result | Which did better? |
|---|---|---|---|---|
| Please how do I recover my bag.| category: Lost & Found| [Delays & Disruptions] |Lost & Found | keyword|
| How can I book a trip | category: Booking & Scheduling| [Delays & Disruptions] |Booking & Scheduling | keyword|
| Can I get a car | category: Booking & Scheduling| [Delays & Disruptions] |Booking & Scheduling | keyword|
| I missed my pickup | category: Cancellations & Refunds| [Delays & Disruptions] |Booking & Scheduling | None|
