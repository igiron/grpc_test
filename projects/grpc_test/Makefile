PROTOC_FLAGS=--plugin=protoc-gen-go=$(GOPATH)/bin/protoc-gen-go.exe \
             --plugin=protoc-gen-go-grpc=$(GOPATH)/bin/protoc-gen-go-grpc.exe \
             --go_out=. --go_opt=paths=source_relative \
             --go-grpc_out=. --go-grpc_opt=paths=source_relative

.PHONY: proto build run-server run-client

proto:
	protoc $(PROTOC_FLAGS) proto/hello.proto

build:
	go build -o bin/server.exe ./server
	go build -o bin/client.exe ./client

run-server:
	go run ./server

run-client:
	go run ./client
