
Use package github.com/lightningnetwork/lnd as an example.

Because the `main.go` is locate in `github.com/lightningnetwork/lnd/cmd/lncli`, so execute:

```
go-callvis github.com/lightningnetwork/lnd/cmd/lncli
```
then the browser will open link http://localhost:7878/ automatically, showing the dependency graph of the whole project.

![](https://user-images.githubusercontent.com/19926174/56212633-ff836580-608c-11e9-9ffc-bbc0130eee27.png)

But the graph is too complex, so many lines tangle together, which is hard to analyse.


## `-focus` flag
To focus in one module of it, for example `input` module, you can add `-focus` flag followed by the the name or the path of `input` module:
```
go-callvis -focus input github.com/lightningnetwork/lnd/cmd/lncli
```

or

```
go-callvis -focus github.com/lightningnetwork/lnd/input github.com/lightningnetwork/lnd/cmd/lncli
```

> -focus string
>
>   Focus package with import path or name. (default: main)
>
> https://github.com/TrueFurby/go-callvis

![](https://user-images.githubusercontent.com/19926174/56212634-ff836580-608c-11e9-91ed-dd11e91060c8.png)

## `-group` flag

It can make the graph more organized. There are 2 kinds of group: pkg, type.

After add `-group type`:
```
go-callvis --group type -focus input github.com/lightningnetwork/lnd/cmd/lncli
```

Some dependencies will be grouped into boxes with different types:

![](https://user-images.githubusercontent.com/19926174/56212635-001bfc00-608d-11e9-8b02-4bd4c46d1947.png)

After add `-group pkg,type`(notice that it's not `-group pkg, type`, which has an extra space):
```
go-callvis --group pkg,type -focus input github.com/lightningnetwork/lnd/cmd/lncli
```

Some packages will be grouped into boxes of different modules, for example `fmt`.

![](https://user-images.githubusercontent.com/19926174/56212637-00b49280-608d-11e9-8cf2-85e15b45aa28.png)

Box of packages can be clicked, to focus on that. After click on the box of `btcutil`, browser jump to link of http://localhost:7878/?f=github.com/btcsuite/btcutil.

![](https://user-images.githubusercontent.com/19926174/56212638-00b49280-608d-11e9-9d64-c9abec6f9314.png)

> -group string
>
> Grouping functions by packages and/or types. [pkg, type] (separated by comma)
>
> https://github.com/TrueFurby/go-callvis


## `-nostd` flag

It makes packages in standard library ignored, makes the graph simpler.
```
go-callvis -nostd --group pkg,type -focus input github.com/lightningnetwork/lnd/cmd/lncli
```

![](https://user-images.githubusercontent.com/19926174/56212639-014d2900-608d-11e9-8268-db90bc918a38.png)

> -nostd
>
> ​	Omit calls to/from packages in standard library.
>
> https://github.com/TrueFurby/go-callvis

## `-limit` flag

Only show package from this package path:
```
go-callvis -nostd -group pkg,type -limit github.com/lightningnetwork/lnd github.com/lightningnetwork/lnd/cmd/lncli
```
Only packages defined in github.com/lightningnetwork/lnd will be shown, 3rd party packages like `grpc, btcutil` will be ignored.
![](https://user-images.githubusercontent.com/19926174/56258389-fc768c80-6101-11e9-85f7-3fd4690aab0a.png)

> -limit string
>
>    Limit package paths to prefix. (separated by comma)
>
> https://github.com/TrueFurby/go-callvis

## `-nointer` flag
Internal calls of package `main` take too much space, they can be ignored with `-nointer` flag:
```
go-callvis -nostd -nointer -group pkg,type -limit github.com/lightningnetwork/lnd github.com/lightningnetwork/lnd/cmd/lncli
```
![image](https://user-images.githubusercontent.com/19926174/56259017-35176580-6104-11e9-9eb7-6cbbc8121f4b.png)


## `-ignore` flag

Because package `lnrpc` takes too much space, `-ignore` flag can be used to ignore it：
```
go-callvis -nostd -nointer -group pkg,type -limit github.com/lightningnetwork/lnd -ignore github.com/lightningnetwork/lnd/lnrpc github.com/lightningnetwork/lnd/cmd/lncli
```

![](https://user-images.githubusercontent.com/19926174/56258890-b7ebf080-6103-11e9-9aa6-94dcd26a4754.png)

But now, there are too less details, `-nointer` flag can be deleted to show more details inside package `main`

```
go-callvis -nostd -group pkg,type -limit github.com/lightningnetwork/lnd -ignore github.com/lightningnetwork/lnd/lnrpc github.com/lightningnetwork/lnd/cmd/lncli
```

![image](https://user-images.githubusercontent.com/19926174/56259230-e7e7c380-6104-11e9-8a27-9e125f31df76.png)
