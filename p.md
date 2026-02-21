"You are an expert database architect and crypto trading educator. I am building a gamified trading app. Generate the content for Module 1, Chapter 1: What is Crypto? >
You must output strictly in a JSON array format. Do not include any conversational text. Generate 5 interactive questions. Use this schema:
id: string (unique identifier)
type: string (must be either "multiple_choice", "true_false", or "flashcard")
question: string (short and punchy)
options: array of objects with id, text, and is_correct boolean (only for multiple_choice)
explanation: string (a 1-sentence explanation shown when the user gets it wrong, focusing on trading reality)."

Step 2: Validate the Output
The AI will spit out a perfect JSON block. It will look like this:

JSON
[
  {
    "id": "m1_c1_q1",
    "type": "multiple_choice",
    "question": "What is the main difference between fiat money and cryptocurrency?",
    "options": [
      {"id": "A", "text": "Fiat is digital, crypto is physical.", "is_correct": false},
      {"id": "B", "text": "Fiat is controlled by a central bank, crypto is decentralized.", "is_correct": true},
      {"id": "C", "text": "Crypto never loses its value.", "is_correct": false}
    ],
    "explanation": "Cryptocurrencies rely on decentralized networks (like a blockchain) rather than a central authority or government."
  }
]

generate for module 1 chapter 3
inside  chapters .. inside it  a folder module one and store the output in a file named chapter 3 - {its-name}..