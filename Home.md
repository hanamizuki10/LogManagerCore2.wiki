Welcome to the LogManagerCore2 wiki!

LogManagerCore2 は、ログファイルを出力するためのクラスライブラリである。<br/>
これは、忘備録としてGitHubにアップロードしています。<br/>

# ■利用パッケージ<br/>
このプロジェクトは、NuGetを利用して、以下のパッケージをインストールさせています。<br/>
*Microsoft.AspNetCore（2.2.0）<br/>
　　　　configファイルを取り込むために利用<br/>
　　　　このパッケージをインストールしなければ、<br/>
　　　　using Microsoft.Extensions.Configurationが利用できない。<br/>

*System.Text.Encoding.CodePages（4.5.0）<br/>
　　　　日本語文字列のエンコーディングに利用<br/>
　　　　このパッケージをインストールしなければ、以下のロジックが実行時にエラーとなる。<br/>
　　　　　Encoding.GetEncoding("shift_jis");<br/>
　　　　※発生する例外※<br/>
`ArgumentException: 'shift_jis' is not a supported encoding name.For information on defining a custom encoding, see the documentation for the Encoding.RegisterProvider method.`<br/>

　　　　この例外を発生させないためには、当パッケージを追加インストールして、<br/>
　　　　以下の命令文をEncoding.GetEncoding("shift_jis")の前に呼び出す。<br/>
　　　　　Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);  <br/>

***
※LogManagerCore2UnitTestは、今は、まだ内容が適当である。

