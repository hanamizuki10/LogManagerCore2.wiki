Welcome to the LogManagerCore2 wiki!

これは、忘備録としてGitHubにアップロードしています。
ログファイルを出力するためのクラスライブラリ

# ■利用パッケージ
このプロジェクトは、NuGetを利用して、以下のパッケージをインストールさせています。
　* ・Microsoft.AspNetCore（2.2.0）
　　　　configファイルを取り込むために利用
　　　　このパッケージをインストールしなければ、
　　　　using Microsoft.Extensions.Configurationが利用できない。

　* ・System.Text.Encoding.CodePages（4.5.0）
　　　　日本語文字列のエンコーディングに利用
　　　　このパッケージをインストールしなければ、以下のロジックが実行時にエラーとなる。
　　　　　Encoding.GetEncoding("shift_jis");
　　　　※発生する例外※
　　　　　ArgumentException: 'shift_jis' is not a supported encoding name. 
         For information on defining a custom encoding, see the documentation for the Encoding.RegisterProvider method.
　　　　この例外を発生させないためには、当パッケージを追加インストールして、
　　　　以下の命令文をEncoding.GetEncoding("shift_jis")の前に呼び出す。
　　　　　Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);  
