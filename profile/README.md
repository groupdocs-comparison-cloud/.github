<h1 align="center">☁️ GroupDocs.Comparison Cloud</h1>

<h3 align="center">Document Comparison Cloud API for Change Detection</h3>

<p align="center">
  <strong>GroupDocs.Comparison Cloud</strong> is an enterprise-grade REST API for comparing documents and highlighting differences. Detect changes in text, tables, images, and shapes across Word, PDF, Excel, PowerPoint, and more — then download a difference report you can merge or review, with no third-party desktop software.
</p>

[![Product Page](https://img.shields.io/badge/Product%20Page-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.cloud/comparison/)
[![Docs](https://img.shields.io/badge/Docs-2865E0?style=for-the-badge&logo=Hugo&logoColor=white)](https://docs.groupdocs.cloud/comparison)
[![Demos](https://img.shields.io/badge/Demos-2865E0?style=for-the-badge&logo=appveyor&logoColor=white)](https://products.groupdocs.app/comparison/family)
[![API](https://img.shields.io/badge/API-2865E0?style=for-the-badge&logo=html5&logoColor=white)](https://reference.groupdocs.cloud/comparison/)
[![Blog](https://img.shields.io/badge/Blog-2865E0?style=for-the-badge&logo=WordPress&logoColor=white)](https://blog.groupdocs.cloud/categories/groupdocs.comparison-cloud-product-family)
[![Search](https://img.shields.io/badge/Search-2865E0?style=for-the-badge&logo=searchengin&logoColor=white)](https://search.groupdocs.cloud/)
[![Support](https://img.shields.io/badge/Support-2865E0?style=for-the-badge&logo=Discourse&logoColor=white)](https://forum.groupdocs.cloud/c/comparison/9)
[![Temp License](https://img.shields.io/badge/Temp%20License-2865E0?style=for-the-badge&logo=rocket&logoColor=white)](https://purchase.groupdocs.cloud/cloud/trial/)


## 📂 Cloud SDKs & Repositories

SDKs are grouped by platform. Each example compares two Word documents using the [Compare documents](https://docs.groupdocs.cloud/comparison/compare-documents/) API. The same call is shown first as plain REST (cURL), then for each SDK.

### 📡 cURL (REST API)

Call the Comparison Cloud REST API directly (no SDK). Obtain a JWT from the [token endpoint](https://docs.groupdocs.cloud/comparison/compare-documents/) (`client_credentials`), then compare:

```bash
# Get JWT (Client Id / Client Secret from https://dashboard.groupdocs.cloud)
curl -v "https://api.groupdocs.cloud/connect/token" \
  -X POST \
  -d "grant_type=client_credentials&client_id=$CLIENT_ID&client_secret=$CLIENT_SECRET" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "Accept: application/json"

# Compare documents
curl -v "https://api.groupdocs.cloud/v2.0/comparison/comparisons" \
  -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -d '{
    "SourceFile": {
      "FilePath": "source_files/word/source.docx"
    },
    "TargetFiles": [
      {
        "FilePath": "target_files/word/target.docx"
      }
    ],
    "OutputPath": "output/result.docx"
  }'
```

See more: [Compare documents](https://docs.groupdocs.cloud/comparison/compare-documents/) (cURL example).

### 🌐 .NET (C#, ASP.NET)

.NET SDK for GroupDocs.Comparison Cloud — .NET Core and .NET Framework.

* **[groupdocs-comparison-cloud-dotnet](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-dotnet)** — SDK  
* **[groupdocs-comparison-cloud-dotnet-samples](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-dotnet-samples)** — Examples

```csharp
var configuration = new Configuration(MyClientId, MyClientSecret);
var apiInstance = new CompareApi(configuration);

var options = new ComparisonOptions
{
    SourceFile = new FileInfo { FilePath = "source_files/word/source.docx" },
    TargetFiles = new List<FileInfo> { new FileInfo { FilePath = "target_files/word/target.docx" } },
    OutputPath = "output/result.docx"
};
var response = apiInstance.Comparisons(new ComparisonsRequest(options));
```

### ☕ Java

Java SDK for the GroupDocs.Comparison Cloud REST API.

* **[groupdocs-comparison-cloud-java](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-java)** — SDK  
* **[groupdocs-comparison-cloud-java-samples](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-java-samples)** — Examples

```java
Configuration configuration = new Configuration(MyClientId, MyClientSecret);
CompareApi apiInstance = new CompareApi(configuration);

FileInfo sourceFileInfo = new FileInfo();
sourceFileInfo.setFilePath("source_files/word/source.docx");
FileInfo targetFileInfo = new FileInfo();
targetFileInfo.setFilePath("target_files/word/target.docx");

ComparisonOptions options = new ComparisonOptions();
options.setSourceFile(sourceFileInfo);
options.addTargetFilesItem(targetFileInfo);
options.setOutputPath("output/result.docx");

Link response = apiInstance.comparisons(new ComparisonsRequest(options));
```

### 🐘 PHP

PHP SDK for the GroupDocs.Comparison Cloud REST API.

* **[groupdocs-comparison-cloud-php](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-php)** — SDK  
* **[groupdocs-comparison-cloud-php-samples](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-php-samples)** — Examples

```php
use GroupDocs\Comparison\Model;
use GroupDocs\Comparison\Model\Requests;

$configuration = new GroupDocs\Comparison\Configuration();
$configuration->setAppSid($ClientId);
$configuration->setAppKey($ClientSecret);
$apiInstance = new GroupDocs\Comparison\CompareApi($configuration);

$sourceFile = new Model\FileInfo();
$sourceFile->setFilePath("source_files/word/source.docx");
$targetFile = new Model\FileInfo();
$targetFile->setFilePath("target_files/word/target.docx");

$options = new Model\ComparisonOptions();
$options->setSourceFile($sourceFile);
$options->setTargetFiles([$targetFile]);
$options->setOutputPath("output/result.docx");

$response = $apiInstance->comparisons(new Requests\ComparisonsRequest($options));
```

### 📦 Node.js (JavaScript / TypeScript)

Node.js SDK for the GroupDocs.Comparison Cloud REST API.

* **[groupdocs-comparison-cloud-node](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-node)** — SDK  
* **[groupdocs-comparison-cloud-node-samples](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-node-samples)** — Examples

```javascript
const comparison_cloud = require("groupdocs-comparison-cloud");
const compareApi = comparison_cloud.CompareApi.fromKeys(clientId, clientSecret);

let source = new comparison_cloud.FileInfo();
source.filePath = "source_files/word/source.docx";
let target = new comparison_cloud.FileInfo();
target.filePath = "target_files/word/target.docx";

let options = new comparison_cloud.ComparisonOptions();
options.sourceFile = source;
options.targetFiles = [target];
options.outputPath = "output/result.docx";

let response = await compareApi.comparisons(new comparison_cloud.ComparisonsRequest(options));
```

### 🐍 Python

Python SDK for the GroupDocs.Comparison Cloud REST API.

* **[groupdocs-comparison-cloud-python](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-python)** — SDK  
* **[groupdocs-comparison-cloud-python-samples](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-python-samples)** — Examples

```python
import groupdocs_comparison_cloud

api_instance = groupdocs_comparison_cloud.CompareApi.from_keys(client_id, client_secret)

source = groupdocs_comparison_cloud.FileInfo()
source.file_path = "source_files/word/source.docx"
target = groupdocs_comparison_cloud.FileInfo()
target.file_path = "target_files/word/target.docx"

options = groupdocs_comparison_cloud.ComparisonOptions()
options.source_file = source
options.target_files = [target]
options.output_path = "output/result.docx"

response = api_instance.comparisons(groupdocs_comparison_cloud.ComparisonsRequest(options))
```

### 💎 Ruby

Ruby SDK for the GroupDocs.Comparison Cloud REST API.

* **[groupdocs-comparison-cloud-ruby](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-ruby)** — SDK  
* **[groupdocs-comparison-cloud-ruby-samples](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-ruby-samples)** — Examples

```ruby
require 'groupdocs_comparison_cloud'

api_instance = GroupDocsComparisonCloud::CompareApi.from_keys($client_id, $client_secret)

source = GroupDocsComparisonCloud::FileInfo.new
source.file_path = "source_files/word/source.docx"
target = GroupDocsComparisonCloud::FileInfo.new
target.file_path = "target_files/word/target.docx"

options = GroupDocsComparisonCloud::ComparisonOptions.new
options.source_file = source
options.target_files = [target]
options.output_path = "output/result.docx"

response = api_instance.comparisons(GroupDocsComparisonCloud::ComparisonsRequest.new(options))
```

### 🔷 Salesforce and Apex

Use GroupDocs.Comparison Cloud from Salesforce via Apex. Deploy the Cloud SDK for Apex, then call the Comparison API from your org.

* **[groupdocs-comparison-cloud-apex](https://github.com/groupdocs-comparison-cloud/groupdocs-comparison-cloud-apex)** — GroupDocs.Comparison Cloud SDK for Apex

After deploying the SDK and adding `https://api.groupdocs.cloud` in **Remote Site Settings**, you can compare documents from Apex as follows (see [Compare documents](https://docs.groupdocs.cloud/comparison/compare-documents/) for the full published example including uploads):

```apex
Configuration config = new Configuration('YOUR_API_KEY', 'YOUR_API_SECRET');
CompareApi compareApi = new CompareApi(config);

ComparisonOptions options = new ComparisonOptions();
options.SourceFile = new FileInfo();
options.SourceFile.FilePath = 'source_files/word/source.docx';

options.TargetFiles = new List<FileInfo>();
FileInfo targetFile = new FileInfo();
targetFile.FilePath = 'target_files/word/target.docx';
options.TargetFiles.add(targetFile);

options.OutputPath = 'output/result.docx';

Link response = compareApi.comparisons(new ComparisonsRequest(options));
```

---

### Business Use Cases

* **Contract redlines** — Compare revised agreements and produce a highlighted difference report.
* **Policy versioning** — Detect wording changes between policy revisions for compliance review.
* **Editorial QA** — Spot unintended edits between drafts before publication.
* **Spreadsheet audits** — Compare Excel workbooks to find formula or value changes.
* **Legal discovery** — Generate visual difference packs for opposing counsel or courts.

---

## 🔑 API Key & Authentication

Use **Client ID** and **Client Secret** from [GroupDocs Cloud Dashboard](https://dashboard.groupdocs.cloud) to authenticate. Set them in your SDK configuration (e.g. `Configuration`, `from_keys`, or environment variables) before calling the API.

---

## ✅ Key Features & Benefits

| Feature | Description |
|--------|-------------|
| **Multi-format compare** | Word, PDF, Excel, PowerPoint, images, diagrams, and more. |
| **Change detection** | Text, tables, images, shapes, and style differences. |
| **Visual highlighting** | Color-coded added, deleted, and modified content. |
| **Accept / reject** | Apply or reject detected changes when merging revisions. |
| **Custom styling** | Customize how changes are marked in the result document. |
| **Apex / Salesforce** | Call Comparison Cloud from Salesforce with the Apex SDK. |

---

## 🆘 Technical Support & Resources

| Resource | Link |
|----------|------|
| **Documentation** | [GroupDocs.Comparison Cloud Docs](https://docs.groupdocs.cloud/comparison/) — guides, API reference, and SDK usage. |
| **Support forum** | [GroupDocs Cloud Free Support Forum](https://forum.groupdocs.cloud/c/comparison/9) — ask questions and report issues. |
| **Temporary license** | [Get a free trial](https://purchase.groupdocs.cloud/cloud/trial/) — full-feature evaluation. |
| **Live demo** | [GroupDocs.Comparison apps](https://products.groupdocs.app/comparison/family) — try comparison in the browser. |
| **API reference** | [REST API Reference](https://reference.groupdocs.cloud/comparison/) — Swagger/OpenAPI. |

---

## 🏷️ Tags

`document-comparison` `compare-documents` `diff-documents` `redline` `change-detection` `pdf-compare` `word-compare` `excel-compare` `comparison-api` `groupdocs-comparison-cloud` `comparison-sdk` `salesforce-apex`
