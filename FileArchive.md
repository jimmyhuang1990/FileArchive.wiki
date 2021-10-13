  #set folder path
  $log_path =  $args[0];
  $7zip_path = $args[1];
  #write-host "執行中..." 
  # set min age of files
  $max_days = $args[2];

  # get the current date
  $curr_date = Get-Date

  # determine how far back we go based on current date
  $zip_date = $curr_date.AddDays($max_days)

  # filter files
  Get-ChildItem $log_path -Recurse   | Where-Object { ($_.LastWriteTime -lt 
  $zip_date) -and ($_.psIsContainer -eq $false)  -and ($_.FullName -notmatch 'archive')} |

   ForEach {

  $a =Split-Path -parent $_.FullName.Replace( $log_path,'')
  $Zip =  $log_path + "\archives$a\{0:yyyy}-{0:MM}-{0:dd}.zip" -f $_.LastWriteTime
  #write-host "正在壓縮 " $_.FullName "to" $Zip 
  &$7zip_path u -tzip $Zip $_.FullName |Out-Null
   }
   Get-ChildItem -Path $log_path -Recurse -File  | Where-Object { ($_.LastWriteTime -lt $zip_date)} | Remove-Item -Recurse #-whatif
  # write-host "END"
   