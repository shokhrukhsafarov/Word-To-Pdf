# Word to PDF Converter

Converts `.docx` files to PDF via a REST API. Built with Go, using Gin for the HTTP layer, gRPC for internal communication, and LibreOffice for the actual conversion.

## Stack

- **Go** — server and client
- **Gin** — HTTP server
- **gRPC / Protobuf** — communication between HTTP server and converter
- **LibreOffice** — headless document conversion

## Usage

Start the gRPC server:

```bash
go run ./server
```

Start the HTTP server:

```bash
go run ./client
```

Send a `.docx` file:

```bash
curl -X POST http://localhost:8080/convert \
  -F "file=@document.docx" \
  --output result.pdf
```

## Requirements

- Go 1.19+
- LibreOffice installed and available in PATH
