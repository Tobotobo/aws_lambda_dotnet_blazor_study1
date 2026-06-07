# aws_lambda_dotnet_blazor_study1>

## 概要

* .NET Blazor
* Static SSR
* Fluent UI Blazor
* AWS Lambda Hosting

## 詳細

### Fluent UI Blazor テンプレートのインストール

Microsoft Fluent UI Blazor library
https://github.com/microsoft/fluentui-blazor

https://www.nuget.org/packages/Microsoft.FluentUI.AspNetCore.Templates/

```bash
dotnet new install Microsoft.FluentUI.AspNetCore.Templates@4.14.2
```

### プロジェクト作成

AWS Lambda for .NET  
https://github.com/aws/aws-lambda-dotnet  

```bash
$p = "DotnetStudy"; dotnet new fluentblazor -n $p -int None --no-https
$p = "DotnetStudy"; dotnet add $p package Amazon.Lambda.AspNetCoreServer.Hosting
```

DotnetStudy\Program.cs  
以下を追加
```cs
builder.Services.AddAWSLambdaHosting(LambdaEventSource.HttpApi);
```

### 実行

run
```bash
$p = "DotnetStudy"; dotnet run --project $p
```

watch
```bash
$p = "DotnetStudy"; dotnet watch --project $p
```

### 発行

```bash
$p = "DotnetStudy"; dotnet publish -r linux-x64 $p
$p = "DotnetStudy"; tar.exe -a -c -f "./publish.zip" -C "./$p/bin/Release/net10.0/linux-x64/publish" .
```

※注意  
zip にする際、PowerShell の Compress-Archive は使用しないこと。  
パス区切りがスラッシュではなくバックスラッシュなため、Linux 環境で正常に解凍されない場合がある。  

### Counter ページ追加

※TODO: Fluent UI Blazor のコンポーネントに置き換える

DotnetStudy\Components\Pages\Counter.razor
```cs
@page "/counter"

<h1>Counter</h1>

<p>Current count: @_counterFormModel.CurrentCount</p>

<EditForm method="post"
          FormName="counter"
          Model="_counterFormModel"
          OnSubmit="@UpdateCount">

    <input type="hidden" name="@nameof(CounterFormModel.CurrentCount)" value="@_counterFormModel.CurrentCount" />

    <button type="submit" name="@nameof(CounterFormModel.Action)" value="@CounterFormAction.Decrement">-</button>
    <button type="submit" name="@nameof(CounterFormModel.Action)" value="@CounterFormAction.Increment">+</button>

</EditForm>

@code {
    [SupplyParameterFromForm(FormName = "counter", Name = "")]
    private CounterFormModel _counterFormModel { get; set; } = default!;

    protected override void OnInitialized()
    {
        _counterFormModel ??= new CounterFormModel();
    }

    private void UpdateCount()
    {
        _counterFormModel.CurrentCount = _counterFormModel.Action switch
        {
            CounterFormAction.Increment => _counterFormModel.CurrentCount + 1,
            CounterFormAction.Decrement => _counterFormModel.CurrentCount - 1,
            _ => _counterFormModel.CurrentCount
        };

        _counterFormModel.Action = null;
    }

    private sealed class CounterFormModel
    {
        public int CurrentCount { get; set; }

        public CounterFormAction? Action { get; set; }
    }

    private enum CounterFormAction
    {
        Increment,
        Decrement
    }
}
```

DotnetStudy\Components\Layout\NavMenu.razor  
`FluentNavMenu` に以下を追加
```cs
<FluentNavLink Href="counter" Icon="@(new Icons.Regular.Size20.AnimalCat())" IconColor="Color.Accent">Counter</FluentNavLink>
```

### Antiforgery の無効化（非推奨）

※TODO: 無効化せず実行する方法

ASP.NET Core Blazor 認証と承認 - 偽造防止のサポート  
https://learn.microsoft.com/ja-jp/aspnet/core/blazor/security/?view=aspnetcore-10.0&tabs=visual-studio  

クロスサイト リクエスト フォージェリ (CSRF/XSRF) の脅威を軽減するためにエンドポイントの偽造防止保護機能。  
Lambda でホスティングした際、EditForm のサブミットで `Error: 400 Bad Request` が発生する。  
以下は暫定対処として保護機能を無効にする。非推奨  

DotnetStudy\Components\_Imports.razor  
以下を追加  
```cs
@using Microsoft.AspNetCore.Antiforgery
@attribute [RequireAntiforgeryToken(required: false)]
```