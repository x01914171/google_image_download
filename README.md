# 参数配置说明（setting）

| 参数  | 内容                       |
|-----|--------------------------|
| url | 请求路径                     |
| proxies | 本机代理                     |
| shapefile | shp文件路径                  |
| encoding | shp编码方式                  |
| startlevel | 起始层数                     |
| endlevel | 结尾层数                     |
| src | 输出坐标系（espc）              |
| proj | 若有多个投影库，需要指定proj文件,否则可以为空 |
| revolution | 输出分辨率                    |
| outputPath | 结果文件夹名                   |
| tilePath | 切片文件夹名                   |

    下载后在同级文件生成GF2-google文件，存储小图块文件
    在GF2-google-image 文件下生成配准后的拼接文件（爬取的最终结果）