# 使用docker部署Mineru——补坑版

## 碎碎念

1. 由于是windos系统，仅仅装了wsl2与docker desktop直接构建mineru项目会有隐藏bug

2. bug存在于无法使用GPU，这一块还需要进一步安装NVIDIA Container Toolkit

3. 安装NVIDIA Container Toolkit之前先自行安装Ubuntu（我这里是22.04版本,直接官网上下载，然后管理员运行即可）

4. mineru部署与使用可参考CSDN博主「kymowu」，原文链接：https://blog.csdn.net/kymowu/article/details/149189958

5. 推荐一下微软的WSLUI:方便管理与操作

   ![image-20260416201840322](F:\typora_img\image-20260416201840322.png)

   

## 安装NVIDIA Container Toolkit（Ubuntu）

请启动wsl的Ubuntu并打开其终端，可以直接按照官网来[Installing the NVIDIA Container Toolkit — NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)

1.前提条件

```bash
sudo apt-get update && sudo apt-get install -y --no-install-recommends \
   ca-certificates \
   curl \
   gnupg2
  
```

2.添加NVIDIA官方源

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
```

3.更新源并安装Toolkit：

```bash
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```

## 配置Docker的NVIDIA运行

1.让docker支持NVIDIA GPU运行：

```bash
# 配置nvidia运行时
sudo nvidia-ctk runtime configure --runtime=docker
# 重启Docker使配置生效
sudo systemctl restart docker
```

2.一键验证NVIDIA驱动+容器工具包状态：

```bash
# 同时验证NVIDIA驱动和容器工具包状态 nvidia-smi >/dev/null 2>&1 && echo "NVIDIA driver OK" || (echo "NVIDIA driver issue"; exit 1) && sudo docker info 2>/dev/null | grep -q "Runtime.*nvidia" && echo "NVIDIA Container Toolkit OK" || (echo "NVIDIA Container Toolkit not configured"; exit 1)
```

- 若输出 `NVIDIA driver OK` + `NVIDIA Container Toolkit OK`，说明驱动和工具包均配置正常；
- 若输出 `NVIDIA driver issue`，需先排查NVIDIA显卡驱动安装问题；
- 若输出 `NVIDIA Container Toolkit not configured`，需重新执行3.1-3.3步骤配置Toolkit。

3.在docker desktop修改配置：设置→docker engine

```
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "15GB",
      "enabled": true
    }
  },
  "experimental": false,
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://docker.imgdb.de",
    "https://docker-0.unsee.tech",
    "https://docker.hlmirror.com",
    "https://docker.1ms.run",
    "https://func.ink",
    "https://lispy.org",
    "https://docker.xiaogenban1993.com"
  ],
  "runtimes": {
    "nvidia": {
      "args": null,
      "path": "nvidia-container-runtime"
    }
  }
}
```

最后重启即可

## 使用 Dockerfile 构建镜像

1. 下载源码项目到本地，进入地址xx/docker/china/Dockerfile，打开终端：

```bash
docker build -t mineru:latest -f Dockerfile .
```

2. 直接在线下载

```bash
wget https://gcore.jsdelivr.net/gh/opendatalab/MinerU@master/docker/china/Dockerfile
docker build -t mineru:latest -f Dockerfile .
```

等它自行拉取镜像，当然我这里有3.0版本的mineru镜像压缩包，可直接导入

```bash
docker load -i mineru-image.tar
```

注意：此时镜像名为mineru-sglang:latest，为方便可直接对镜像改名,

```bash
docker tag mineru-sglang:latest mineru:latest
```

## Mineru运行

### 通过 Docker Compose 直接启动服务

```bash
# 下载 compose.yaml 文件
wget https://gcore.jsdelivr.net/gh/opendatalab/MinerU@master/docker/compose.yaml
```
---

### 第一种：启动openai兼容接口服务
并通过`vlm-http-client`后端连接`openai-server`
  ```bash
  docker compose -f compose.yaml --profile openai-server up -d
  ```
  >[!TIP]
  >在另一个终端中通过http client连接openai server（只需cpu与网络，不需要vllm环境）
  >
  >```bash
  >mineru -p <input_path> -o <output_path> -b vlm-http-client -u http://<server_ip>:30000
  >```

---

![image-20260416204823680](F:\typora_img\image-20260416204823680.png)

查看容器状态

### 容器内部使用mineru

1.进入容器内部：

```
docker exec -it mineru-openai-server /bin/bash
```

会看到rootxxxx#

2.由于是在容器内运行mineru，因此所需的处理的文件必须挂载到容器内部：

这里用临时例子说明：(即下次再启动时文件将不存在)

首先创建个输出文件，然后复制文件

![image-20260416205756268](F:\typora_img\image-20260416205756268.png)

```bash
 docker cp "D:\xxx" mineru-openai-server:/vllm-workspace
```

通过ls -l 查看是否复制进去

![image-20260416205647765](F:\typora_img\image-20260416205647765.png)

3.运行一下试试：

```bash
mineru -p /vllm-workspace/test.pdf -o \vllm-workspace\output
```

![image-20260416210150031](F:\typora_img\image-20260416210150031.png)

4.在windows本地查看结果：首先找一下结果hybrid_auto

![image-20260416210339914](F:\typora_img\image-20260416210339914.png)

复制到本地里 

```
docker cp mineru-openai-server:/vllm-workspace/vllm-workspaceoutput/test/hybrid_auto D:\xx
```

![image-20260416210444416](F:\typora_img\image-20260416210444416.png)

打开就可以看到相关文件

### 第二种：启动本地API 服务

  ```bash
  docker compose -f compose.yaml --profile api up -d
  ```
  >[!TIP]
  >在浏览器中访问 `http://<server_ip>:8000/docs` 查看API文档。

或者

```bash
docker run --rm -it --gpus=all  -p 8000:8000  mineru-sglang:latest /bin/bash
mineru-api --host 0.0.0.0 --port 8000
```

访问接口文档。在浏览器中访问 http://127.0.0.1:8000/docs 查看API文档（忘截图了）

在python里调用api进行pdf文件处理：代码示例（参考csdn博主kymowu）此代码生成的结果无法返回图像，可在代码中修改 ('return_images', (None, 'true')),

```python
import requests
import json
from tqdm import tqdm
from pathlib import Path
 
# === 参数配置 ===
api_url = "http://127.0.0.1:8000/file_parse"
input_folder = Path(r"D:\iFiles\mineru\input")    # 设置为自己的输入文件路径
output_folder = Path(r"D:\iFiles\mineru\output")  # 设置为自己的输出文件路径
output_folder.mkdir(parents=True, exist_ok=True)
 
# === Markdown 简单清洗函数 ===
def clean_markdown(raw_text):
    text = raw_text.replace('\\n', '\n').replace('\\t', '\t').replace('\\\\', '\\')
    text = text.strip('\"')
    lines = text.splitlines()
    cleaned_lines = []
    for line in lines:
        stripped = line.strip()
        if stripped == '' and (not cleaned_lines or cleaned_lines[-1] == ''):
            continue
        cleaned_lines.append(stripped)
    return '\n'.join(cleaned_lines)
 
# === 获取所有 PDF 文件 ===
pdf_files = list(input_folder.glob("*.pdf"))
 
# === 批量处理 ===
for pdf_file in tqdm(pdf_files, desc="正在处理 PDF 文件"):
    print(f"\n➡️ 正在处理: {pdf_file.name}")
 
    with open(pdf_file, "rb") as f:
        files = [
            ('files', (pdf_file.name, f, 'application/pdf')),
            ('parse_method', (None, 'auto')),
            ('is_json_md_dump', (None, 'true')),
            ('output_dir', (None, '/tmp/output')),
            ('return_content_list', (None, 'false')),
            ('return_layout', (None, 'false')),
            ('return_info', (None, 'false')),
            ('return_images', (None, 'false')),
        ]
 
        headers = {
            'accept': 'application/json',
        }
 
        response = requests.post(api_url, files=files, headers=headers)
 
    if response.status_code == 200:
        print(f"✅ 成功: {pdf_file.name}")
 
        try:
            result = json.loads(response.text)
 
            # 🚩 修复：从嵌套结构中获取 md_content
            filename_key = pdf_file.stem
            md_raw = result.get("results", {}).get(filename_key, {}).get("md_content", "")
 
        except json.JSONDecodeError:
            print("⚠️ 返回内容非 JSON 格式，跳过")
            continue
 
        if not md_raw.strip():
            print("⚠️ md_content 字段为空，跳过")
            continue
 
        # 美化 Markdown 内容
        md_cleaned = clean_markdown(md_raw)
 
        # 保存
        md_path = output_folder / f"{pdf_file.stem}.md"
        with open(md_path, "w", encoding="utf-8") as md_file:
            md_file.write(md_cleaned)
 
        print(f"📄 已保存 Markdown 文件：{md_path}")
 
    else:
        print(f"❌ 失败: {pdf_file.name}")
        print(f"状态码: {response.status_code}")
        print(f"返回信息: {response.text}")

```



---

### 第三种：启动 Gradio WebUI 服务
  ```bash
  docker compose -f compose.yaml --profile gradio up -d
  ```
  >[!TIP]
  > 
  >- 在浏览器中访问 `http://<server_ip>:7860` 使用 Gradio WebUI。

或者

```
docker run --rm -it --gpus=all  -p 7860:7860  mineru-sglang:latest /bin/bash
mineru-gradio --server-name 0.0.0.0 --server-port 7860
```

访问WebUI，运行后通过浏览器访问[http://127.0.0.1:7860](http://127.0.0.1:7860/) 使用 Gradio WebUI，用mineru项目里的test.pdf

![image-20260416210855483](F:\typora_img\image-20260416210855483.png)



![image-20260416210924981](F:\typora_img\image-20260416210924981.png)

### 