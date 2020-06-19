# WSF(Windows Script File)

## Introduce

The file for windows script(WScript)

## Components

### FileSystemObjects

* ReadAll
```vb
set osfile = lwFso.GetFile(lwPathResult & "\os.txt").OpenAsTextStream
OSName = osfile.ReadAll
set osfile = nothing
```
* `object.OpenTextFile(filename[,mode][,option][,format])`
  * http://wsh.style-mods.net/ref_filesystemobject/opentextfile.htm

* `object.CreateTextFile(filename[,option][,format])`
  * http://wsh.style-mods.net/ref_filesystemobject/createtextfile.htm
    * Drives	すべてのドライブ情報を含むDrives コレクションを返します。
    * BuildPath	指定したパスの後ろにファイル名を追加します。
    * CopyFile	ファイルをコピーします。
    * CopyFolder	フォルダをコピーします。
    * CreateFolder	フォルダを作成します。
    * DeleteFile	ファイルを削除します。
    * DeleteFolder	フォルダを削除します。
    * DriveExists	指定したドライブが存在するかどうかを返します。
    * FileExists	指定したファイルが存在するかどうかを返します。
    * FolderExists	指定したフォルダが存在するかどうかを返します。
    * GetAbsolutePathName	指定されたパスの絶対パスを返します。
    * GetBaseName	指定されたパスのベース名を返します。
    * GetDrive	指定したパスからDrive オブジェクトを作成します。
    * GetDriveName	指定したパスに含まれるドライブ名を返します。
    * GetExtensionName	指定したパスに含まれる拡張子を返します。
    * GetFile	指定したパスからFile オブジェクトを作成します。
    * GetFileName	指定したパスに含まれるファイル名を返します。
    * GetFolder	指定したパスからFolder オブジェクトを作成します。
    * GetParentFolderName	指定したファイル、フォルダの親フォルダを返します。
    * GetSpecialFolder	特殊フォルダのFolder オブジェクトを作成します。
    * GetTempName	ランダムにファイル名を生成します。
    * MoveFile	ファイルを移動します。
    * MoveFolder	フォルダを移動します。
    * OpenTextFile	ファイルを開きます。
