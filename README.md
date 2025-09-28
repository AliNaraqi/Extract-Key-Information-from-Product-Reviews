# Extract-Key-Information-from-Product-Reviews
This project is a Streamlit web app that uses OpenAI’s language model via LangChain to automatically extract structured information from unstructured product reviews.
t provides insights into three main aspects of a customer review:

Sentiment → Is the customer happy, unhappy, neutral, or unclear?

Delivery time → How many days it took for the product to arrive.

Price perception → Whether the customer found the product expensive, cheap, neutral, or unclear.

Features

User-friendly Streamlit interface.

Accepts any free-text product review (up to 700 words).

Extracts and displays structured key data in bullet-point format.

Integrates with OpenAI API via LangChain for text analysis.

Secure handling of API keys using .env file or manual entry.
