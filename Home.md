```mermaid

flowchart TD
    A["Perform OCR Using Tesseract"] -->|"Use a tool or library (e.g., PyPDF2 or PDFMiner) to extract text."| B(PDF to Text Conversion)
    B --> C{Output datasets}
    C -->|One| D[Remove OCR artifacts]
    C -->|Two| E[Strip Bibliographies]
    C -->|Three| F[Clean Text w/o Bib]
    F --> G(Text Splitting for Tokenization)
    G --> H{Create Vectorstore}
    I[Create a query for species occurrences] --> J(OpenAI) -->|Search vectorstore|H
    J --> |Compile the extracted species occurrence data|K{Output JSON}
    H --> |Link to Source Document and Page|J 
    J --> |Map between the token and its source document|K
    D --> E
    E --> F
    K --> |Link occurrences to the original document|L(Validation App)
```
