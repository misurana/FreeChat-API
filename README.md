# FreeChat-API
*A professional, high-performance API wrapper for the NVIDIA Nemotron-3 Nano model.*

FreeChat-API provides a seamless interface to interact with the NVIDIA Nemotron-3 Nano large language model. Designed for developers who need a reliable and free way to integrate advanced LLM capabilities into their applications.

## Features
- **NVIDIA Nemotron-3 Nano Support**: Direct integration with one of NVIDIA's most efficient nano models.
- - **Vercel Ready**: Optimized for deployment on Vercel with a pre-configured vercel.json.
  - - **Lightweight & Fast**: Built with Python and Flask for minimal latency.
    - - **Easy Integration**: Simple JSON-based API for quick development.
     
      - ## Tech Stack
      - - **Language**: Python 3.x
        - - **Framework**: Flask
          - - **Deployment**: Vercel / Local Python environment
           
            - ## API Documentation
            - ### Chat Endpoint
            - - **URL**: / (or as configured in index.py)
              - - **Method**: POST
                - - **Body**:
                  -   ```json
                        {
                          "message": "Your prompt here"
                        }
                        ```
                      - **Response**:
                      -   ```json
                            {
                              "reply": "Model response here"
                            }
                            ```

                          ## Getting Started
                          ### Local Setup
                          1. Clone the repository: git clone https://github.com/misurana/FreeChat-API.git
                          2. 2. Install dependencies: pip install -r requirements.txt
                             3. 3. Run the application: python index.py
                               
                                4. ---
                                5. *Powered by NVIDIA & Open Source.*
                                6. 
