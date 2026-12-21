# ogr2postgis
ogr2postgis iterate recursive through a directory tree and prints info about found geo-spatial vector file formats. Optional import files into to a PostGIS database.  

Features:
- Multi-threaded read and import of data - all available CPU cores are used.  

- Each layer of multi-layered files (e.g. GeoPackage and GML) are processes.   

- The first 1.000 features of each layer are read to determine the geometry type. If mixed geometry then "GEOMETRY" is reported. If same geometry but mixed single/multi-part a "(m)" is added to the reported type and features are promoted to multi-part when imported into PostGIS.  

- Layers are attempted to be imported with encoding UTF8. If this fails a retry with a fallback character set is done. Default fallback is LATIN1.   

- Reports projection and authority code for layers. If this information doesn't exist fallback source/target SRS can be set when importing to PostGIS.    

- Parquet and GeoParquet files are read and imported. Parquet files without a geometry column are listed with an empty geometry type. This needs a GDAL build with the Parquet driver (Apache Arrow); if the driver is missing the files are reported with an error.

- CSV files (.csv and .txt) are read. Point geometry is created from X/Y columns, which are found by name (`--x_possible_names` / `--y_possible_names`), and column types can be detected with `--autodetect`.

- Import can create new tables, append to existing ones (`--append`) or empty them first (`--append --truncate`). A timestamp column with the import time can be added with `--timestamp`.

- Output as JSON instead of tables with `--json`, for use in scripts.

- Error reporting for both read and import.   
  
When scanning a directory, files with these extensions are read (case insensitive): .tab, .shp, .gml, .geojson, .gpkg, .gdb, .fgb, .parquet, .csv, .txt. A file given directly on the command line is read regardless of its extension.  
<pre>
Usage: ogr2postgis [options] path

Positional arguments:
path                    [DIRECTORY|FILE]

Optional arguments:
-h --help               shows help message and exits [default: false]
-v --version            prints version information and exits [default: false]
-o --schema             Output PostgreSQL schema. [default: "public"]
-t --t_srs              Fallback target SRS. Will be used if no authority name/code is available. [default: "EPSG:4326"]
-s --s_srs              Fallback source SRS. Will be used if file doesn't contain projection information.
-n --nln                Alternative table name. Can only be used when importing single file - not directories unless --append is used.
-e --encoding           Fallback encoding. Will be used if UTF8 fails [default: "LATIN1"]
-i --import             Import found files into PostgreSQL/PostGIS [default: false]
-p --p_multi            Promote single geometries to multi part. [default: false]
-a --append             Append to existing table instead of creating new. [default: false]
-r --truncate           Truncate table before appending. Only have effect if --append is set. [default: false]
-j --json               Out JSON instead of ascii tables. Useful if output should be processed. [default: false]
-d --autodetect         Auto detect types in CSV files. [default: false]
-T --timestamp          Name of timestamp field. Create a timestamp field in the import table. Omit argument for no timestamp field.
-x --x_possible_names   Specify the potential names of the columns that can contain X/longitude. Only effects CSV. [default: "lon*,Lon*,x,X"]
-y --y_possible_names   Specify the potential names of the columns that can contain Y/latitude. Only effects CSV. [default: "lat*,Lat*,y,Y"]
-c --connection         PGDATASOURCE postgres datasource. E.g."PG:host='addr' dbname='databasename' port='5432' user='x' password='y'"
</pre>

## Graphical interface

`ogr2postgis_gui` does the same as the command line tool in a window.

![The main window listing the layers found in a folder](data/screenshots/main-window.png)

1. Choose **File → Open Files...** (Ctrl+O) or **File → Open Folder...** (Ctrl+Shift+O). The files are analyzed and every layer is listed with driver, feature count, geometry type, projection and any error. Click a column header to sort.
2. Enter the PostgreSQL connection under **File → Settings...**. **Test Connection** checks it before you save.
3. Tick the layers to import (layers that failed to read are shown in red and are not ticked) and choose **Import Selected...** (Ctrl+I).
4. Set the import options and start the import. The options match the command line arguments: schema, table name, target and source SRS, fallback encoding, timestamp column, table mode (create or overwrite, append, or append and truncate), promote to multi part, and the CSV options.

The connection and the import options are remembered between sessions. They are stored in a plain text configuration file, including the database password.

## Flatpak

The repository contains a Flatpak manifest, `flatpak/com.mapcentia.ogr2postgis.yaml`, which packages the graphical interface and the command line tool together with GDAL (including the Parquet driver), PROJ and libpq.

Build and install for the current user:
<pre>
flatpak install flathub org.flatpak.Builder org.freedesktop.Platform//26.08 org.freedesktop.Sdk//26.08
flatpak run org.flatpak.Builder --user --install --force-clean build-flatpak flatpak/com.mapcentia.ogr2postgis.yaml
</pre>

The manifest builds the tagged release from GitHub, not the working tree. A comment at the end of the manifest shows how to build the working tree instead.

Run the graphical interface:
<pre>
flatpak run com.mapcentia.ogr2postgis
</pre>

The Flatpak runs in a sandbox without access to your files. The graphical interface gets access to exactly the files and folders you pick in the file dialogs:
- **Open Folder...** gives access to the chosen folder and everything below it. Use this for formats that consist of several files, such as Shapefile (.shp, .dbf, .shx, .prj) and MapInfo TAB.
- **Open Files...** gives access to the chosen files only. For a Shapefile or TAB file, select all of its files in the dialog, or open the folder instead.
- The File column shows the sandbox path (`/run/user/.../doc/...`) instead of the original path.

The command line tool has no file dialog, so give it access to the data when starting it:
<pre>
flatpak run --filesystem=/path/to/data:ro --command=ogr2postgis com.mapcentia.ogr2postgis [options] /path/to/data
</pre>

To give the app permanent access to a folder, for both the graphical interface and the command line tool:
<pre>
flatpak override --user --filesystem=/path/to/data:ro com.mapcentia.ogr2postgis
</pre>

PostgreSQL must be reached over TCP, e.g. `host='127.0.0.1'`. The Unix socket in `/var/run/postgresql` is not available.
