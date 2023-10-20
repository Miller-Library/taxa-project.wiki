```mermaid

flowchart TD
    A["Perform OCR Using Tesseract"] -->|"Use a tool or library (e.g., PyPDF2 or PDFMiner) to extract text."| B(PDF to Text Conversion)
    B --> C(Output datasets)
    C -->D1
    subgraph ONE
        direction LR
        D1(Text Splitting for Tokenization) --> D2{Create Vectorstore}
        D2 --> D3(OpenAI)
        D3 --|Prompt for clean OCR|-->D2
        D3 -->D4{Clean Text Pages}
    end
    subgraph TWO
        direction LR
        E1(Text Splitting for Tokenization) --> E2{Create Vectorstore}
        E2-->E3(OpenAI)
        E3 --|Prompt to remove bibliography|-->E2
        E3 -->E4{Clean Text w/o Bibliographies}
    end
    D4 --> E1
    E4 --> F1
    E4 -.->|Archive a copy| N(SDR)
    D4 -.->|Archive a copy| N(SDR)
    subgraph notebook["Jupyter Notebook"]
        F1(Text Splitting for Tokenization)--> F2{Vectorstore 1}
        F1-->F3{Vectorstore 2}
        F1 -->F4{Vectorstore 3}
        F2-->F5
        F3-->F5
        F4-->F5
        F5[Create a query for species occurrences] --> F6(OpenAI)
        F5--> F7(Llama2)
    end
    F6 --> K(Compile the extracted species occurrence data and Map between the token and its source document)
    F7-->K
    K-->L{Output JSON}
    L -->|Link occurrences to the original document|M(Validation App)
    P[Input from Amanda and Nicole to tweak the prompt] -.->F5

    style notebook fill:#f9d5e5,stroke:#333,stroke-width:2px
```
