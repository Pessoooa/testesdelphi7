unit Unit1;

interface

uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, Grids, DBGrids, StdCtrls, DB, IBCustomDataSet, IBQuery, IBDatabase;

type
  TForm1 = class(TForm)
    IBDatabase1: TIBDatabase;
    IBTransaction1: TIBTransaction;
    IBQuery1: TIBQuery;
    DataSource1: TDataSource;
    Memo1: TMemo;
    Button1: TButton;
    DBGrid1: TDBGrid;
    procedure Button1Click(Sender: TObject);
    procedure FormCreate(Sender: TObject);
  private
    { Private declarations }
  public
    { Public declarations }
  end;

var
  Form1: TForm1;

implementation

{$R *.dfm}

procedure TForm1.FormCreate(Sender: TObject);
begin
  try
    IBDatabase1.Connected := True;
    IBTransaction1.Active := True;
  except
    on E: Exception do
      ShowMessage('Erro ao conectar ao banco: ' + E.Message);
  end;
end;

procedure TForm1.Button1Click(Sender: TObject);
begin
  try
    // Garante que a conexão está ativa
    if not IBDatabase1.Connected then
      IBDatabase1.Connected := True;

    if not IBTransaction1.Active then
      IBTransaction1.StartTransaction;

    // Executa o SELECT
    IBQuery1.Close;
    IBQuery1.SQL.Clear;
    IBQuery1.SQL.Text := Memo1.Text;
    IBQuery1.Open;
  except
    on E: Exception do
      ShowMessage('Erro ao executar SQL: ' + E.Message);
  end;
end;

end.

