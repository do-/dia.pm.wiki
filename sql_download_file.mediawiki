= Описание =

Инициирует загрузку на клиент файла, хранящегося в BLOB-поле БД. 

Информация о файле берётся из записи таблицы с id = $_REQUEST {id}, данные в которую были ранее записаны при помощи [[sql_upload_file]].

'''Внимание!''' При использовании данной функции необходимо учитывать ограничения на имена файлов, описанные в разделе [[download_file]].

= Синопсис =

 	sql_download_file ({
 		table            => 'docs',
 		path_column      => 'file_path',
 		type_column      => 'file_type',
 		file_name_column => 'file_name',
 # 		body_column      => 'file_body',
 	});