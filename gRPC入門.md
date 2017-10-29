## 概要

### RPC
- **R**emote **P**rocedure **C**all （リモートプロシージャーコール）の略
- プログラムから別のアドレス空間（ネットワーク越しのコンピュータ）にあるプログラムを実行する技術
- 通信する構造化データはバイト列への変換（シリアライズ）が必要（[JSON-RPC](https://ja.wikipedia.org/wiki/JSON-RPC)、[XML-RPC](https://ja.wikipedia.org/wiki/XML-RPC)）

### gRPC
- Google が開発した RPC フレームワーク([公式サイト](https://grpc.io/))
- デフォルトのシリアライザは Google 製の [Protocol Buffers](https://developers.google.com/protocol-buffers/)

## 環境構築
Go でアクセスする環境を構築

- Mac
- Go 1.8

### インストール

```bash
# protocol buffers のインストール
$ brew update
$ brew install protobuf
$ protoc --version
libprotoc 3.4.0

# grpc 関連パッケージのインストール
$ go get google.golang.org/grpc
$ go get -u github.com/golang/protobuf/protoc-gen-go
```

## 動作確認

```bash
# ターミナルを2つ開いて
cd $GOPATH/src/google.golang.org/grpc/examples/helloworld
# それぞれ実行
go run greeter_server/main.go
go run greeter_client/main.go
// client の実行結果
// Greeting: Hello world
```

- 続いて [Update a gRPC service](https://grpc.io/docs/quickstart/go.html) を試してみる

## 分析

`.proto` ファイルがどのようにコンパイルされるかおおまかに調査

### service

1. 定義

- rpc メソッドを定義して、引数と戻り値

```protobuf
service Greeter {
  // Sends a greeting
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}
```

2. コンパイル後

- Client
  - インターフェースとその中に `SayHello` メソッドの型を定義（リクエスト用）
  - grpc パッケージのコネクションオブジェクトを持つ専用の構造体を定義
  - クライアント構造体のコンストラクタ

```go
type GreeterClient interface {
	// Sends a greeting
	SayHello(ctx context.Context, in *HelloRequest, opts ...grpc.CallOption) (*HelloReply, error)
}

type greeterClient struct {
	cc *grpc.ClientConn
}

func NewGreeterClient(cc *grpc.ClientConn) GreeterClient {
	return &greeterClient{cc}
}
```

- Server
  - インターフェースとその中に `SayHello` メソッドの型を定義（レスポンス用）
  - grpc パッケージのサービスレジスターにサービス仕様と Server インターフェースの実装を登録

```go
type GreeterServer interface {
	// Sends a greeting
	SayHello(context.Context, *HelloRequest) (*HelloReply, error)
}

func RegisterGreeterServer(s *grpc.Server, srv GreeterServer) {
	s.RegisterService(&_Greeter_serviceDesc, srv)
}
```

### message

1. 定義

```protobuf
// The request message containing the user's name.
message HelloRequest {
  string name = 1;
}

// The response message containing the greetings
message HelloReply {
  string message = 1;
}
```

2. コンパイル後

- HelloRequest
  - 構造体として定義
  - いくつか関数を実装
  - 構造体フィールドのゲッターを実装

```go
type HelloRequest struct {
	Name string `protobuf:"bytes,1,opt,name=name" json:"name,omitempty"`
}

// 初期化
func (m *HelloRequest) Reset()                    { *m = HelloRequest{} }
// 実装内容を文字列に変換
func (m *HelloRequest) String() string            { return proto.CompactTextString(m) }
// proto.Message インターフェースを実装していないか確認
func (*HelloRequest) ProtoMessage()               {}
func (*HelloRequest) Descriptor() ([]byte, []int) { return fileDescriptor0, []int{0} }

func (m *HelloRequest) GetName() string {
	if m != nil {
		return m.Name
	}
	return ""
}

// HelloReply も同様
```