フォームが送信された際に任意のメールアドレスにメールを送る
申込者に確認メールを送るなど、入力されたメールアドレスにメール通知したい場合は多々あるかと思います。
このような要件はGoogleフォームで標準で用意されている機能では実現できないのですが、Google Apps ScriptのsendEmailを使えば実現可能です。

参考にしたのは下記のサイトです。手順もここを見ればわかります。
```
function sendMail() {
    // メール宛先
    var admin = "admin@example.com"; // 管理者
    var cc    = "";    // Cc:
    var bcc   = admin; // Bcc:
    var reply = admin; // Reply-To:
    var to    = "";    // To:
   
    // 件名、本文、フッター
    var subject = "[お申し込み]"; 
    var body
        = "お申し込みいただき、ありがとうございました。\n\n" 
        + "------------------------------------------------------------\n";
    var footer
        = "------------------------------------------------------------\n\n"
        + "担当 " + admin + "\n";
 
    // スプレッドシートの列名
    var NAME_COL_NAME = '名前';
    var MAIL_COL_NAME = 'メールアドレス';
 
    try{
        // スプレッドシートの操作
        var sh   = SpreadsheetApp.getActiveSheet();
        var rows = sh.getLastRow();
        var cols = sh.getLastColumn();
        var rg   = sh.getDataRange();
      
        // メール件名・本文作成と送信先メールアドレス取得
        for (var j = 1; j <= cols; j++ ) {
            var col_name  = rg.getCell(1, j).getValue();    // カラム名
            var col_value = rg.getCell(rows, j).getValue(); // 入力値
                     
            body += "【"+col_name+"】\n";
            body += col_value + "\n\n"; 
           
            // "名前"欄への入力を宛名に流用する
            if ( col_name === NAME_COL_NAME ) {
                body = col_value+" 様\n\n"+body;
            }
            // "メールアドレス"欄への入力を宛先に流用する
            else if ( col_name == MAIL_COL_NAME ) {
                to = col_value;
            }
        }
         
        // 本文にフッターを追記する
        body += footer;
 
        // 送信先オプション
        var options = {};
        if ( cc )    options.cc      = cc;
        if ( bcc )   options.bcc     = bcc;
        if ( reply ) options.replyTo = reply;
 
        // メール送信
        if ( to ) {
            MailApp.sendEmail(to, subject, body, options);
        }else{
            // 宛先メールアドレスが指定されていない時は管理者のメールアドレスに通知する
            MailApp.sendEmail(admin, "Email address not specified. ", body);
        }
    }catch(e){
        // エラー発生時は管理者のメールアドレスにエラー内容を通知する
        MailApp.sendEmail(admin, "Unknown error occurred. ", e.message);
    } 
 
}
```

Googleドキュメントのフォーム機能からGoogle Apps Scriptを使ってメール送信
http://creazy.net/2011/03/google_form_mailsend.html