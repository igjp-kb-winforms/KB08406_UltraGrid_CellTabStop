# UltraGrid – 特定セルに対してタブストップが入らないようにする方法

UltraGrid の特定のセルに、Tab キーでフォーカスが入らないようにするサンプルです。
対象のセルの `TabStop` を `DefaultableBoolean.False` に、`Activation` を `Activation.Disabled` にすることで、タブストップから外しています。

詳しい解説は、KB 記事「[UltraGrid – 特定セルに対してタブストップが入らないようにする方法](https://kb.jp.infragistics.com/?p=8406)」を参照してください。

## ポイント

- [Form1.cs](KB8406_SampleApp1/Form1.cs): `ultraGrid1_InitializeRow` で、ID が 1 の行の「Col1」列のセルに、`TabStop = False` と `Activation = Disabled` を設定しています。

## 実行方法

Visual Studio でソリューション `KB8406_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0-windows です。パッケージの復元には、Infragistics の NuGet フィードが必要です。 NuGet パッケージは `Infragistics.WinForms.WinGrid` 21.2.77 です。`dotnet build` でビルドできることを確認しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
