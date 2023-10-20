```mermaid

flowchart TD
    A["Perform OCR Using Tesseract"] -->|"Use a tool or library (e.g., PyPDF2 or PDFMiner) to extract text."| B(PDF to Text Conversion)
    B --> C(Output datasets)
    C -->D1
    subgraph ONE
        direction LR
        D1(Text Splitting for Tokenization) --> D2{Create Vectorstore}
        D2 --> D3{Clean Text Pages}
    end
    subgraph TWO
        direction LR
        E1(Text Splitting for Tokenization) --> E2{Create Vectorstore}
        E2-->E3{Clean Text w/o Bibliographies}
    end
    D3 --> E1
    E3 --> F1

    F1(Text Splitting for Tokenization)--> F2{Vectorstore 1}
    F1-->F3{Vectorstore 2}
    F1 -->F4{Vectorstore 3}
    F2-->I
    F3-->I
    F4-->I
    I[Create a query for species occurrences] --> J1(OpenAI)
    I--> J2(Llama2)
    J1 --> K(Compile the extracted species occurrence data and Map between the token and its source document)
    J2-->K
    K-->L{Output JSON}
    L -->|Link occurrences to the original document|M(Validation App)

```
