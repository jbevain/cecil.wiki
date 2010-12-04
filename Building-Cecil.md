Cecil, despite being written in C#3, is usable on a variety of version of the .net framework. You may need to adjust its compilation to suit your needs. By default, the code targets .NET 2.0. The following symbols need to be defined, depending on the version of .net you target:

* NET_3_5
* NET_4_0
* SILVERLIGHT
* CF
