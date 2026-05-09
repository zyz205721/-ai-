# -ai-
一个类工作流的仓库
import zipfile
import os

# 定义临时存放路径
repo_dir = '/mnt/data/pet_ai_video'
os.makedirs(repo_dir, exist_ok=True)

# 创建目录结构
dirs = ['scripts', 'utils', 'examples']
for d in dirs:
    os.makedirs(os.path.join(repo_dir, d), exist_ok=True)

# 创建 README.md
readme_content = """# AI宠物带货视频生成系统

## 功能
- 自动生成宠物短视频脚本
- AI生成图像素材和视频片段
- 自动文本转语音配音
- 视频合成和批量处理

## 使用方法
1. 配置 `utils/config.py` 中的 API Key
2. 运行 `scripts/generate_script.py` 生成脚本
3. 运行 `scripts/generate_images.py` 生成图像素材
4. 运行 `scripts/generate_audio.py` 生成配音
5. 运行 `scripts/assemble_video.py` 合成视频
"""

with open(os.path.join(repo_dir, 'README.md'), 'w', encoding='utf-8') as f:
    f.write(readme_content)

# 创建 requirements.txt
requirements_content = """openclaw
nanobanana
moviepy
"""

with open(os.path.join(repo_dir, 'requirements.txt'), 'w', encoding='utf-8') as f:
    f.write(requirements_content)

# 创建示例脚本文件
scripts = {
    'scripts/generate_script.py': """from utils.api_client import OpenClawClient

def generate_video_script(product_name):
    client = OpenClawClient(api_key="YOUR_OPENCLAW_KEY")
    prompt = f"生成一个宠物带货短视频脚本，展示产品: {product_name}"
    script = client.generate_text(prompt)
    return script

if __名字__ == "__main__":
    script = generate_video_script("智能宠物喂食器")
    print("生成的脚本：\\n", script)
""",
    'scripts/generate_images.py': """from utils.api_client import NanoBananaClient

def generate_video_assets(scene_prompt):
    client = NanoBananaClient(api_key="YOUR_NANOBANANA_KEY")
    images = client.generate_images(scene_prompt, count=5)
    return images

if __名字__ == "__main__":
    imgs = generate_video_assets("可爱猫咪玩耍在智能喂食器旁")
    for i, img in enumerate(imgs):
        img.save(f"examples/scene_{i}.png")
""",
    'scripts/assemble_video.py': """from moviepy.editor import ImageSequenceClip, AudioFileClip

def assemble_video(images, audio_file, output_file="examples/final_video.mp4"):
    clip = ImageSequenceClip(images, fps=15)
    audio = AudioFileClip(audio_file)
    clip = clip.set_audio(audio)
    clip.write_videofile(output_file, codec="libx264")

if __名字__ == "__main__":
    images = [f"examples/scene_{i}.png" for i in range(5)]
    assemble_video(images, "examples/demo_audio.mp3")
""",
    'utils/api_client.py': """class OpenClawClient:
    def __init__(self, api_key):
        self.api_key = api_key
    def generate_text(self, prompt):
        return "示例脚本生成结果: " + prompt

class NanoBananaClient:
    def __init__(self, api_key):
        self.api_key = api_key
    def generate_images(self, prompt, count=1):
        from PIL import Image
        return [Image.new('RGB', (256, 256), color='pink') for _ in range(count)]
""",
    'utils/config.py': """# 配置你的 API Key
OPENCLAW_API_KEY = "your_openclaw_key"
NANOBANANA_API_KEY = "your_nanobanana_key"
"""
}

# 写入脚本文件
for path, content in scripts.items():
    full_path = os.path.join(repo_dir, path)
    with open(full_path, 'w', encoding='utf-8') as f:
        f.write(content)

# 打包成 ZIP 文件
zip_path = '/mnt/data/pet_ai_video_repo.zip'
with zipfile.ZipFile(zip_path, 'w', zipfile.ZIP_DEFLATED) as zipf:
    for root, _, files in os.walk(repo_dir):
        for file in files:
            file_path = os.path.join(root, file)
            arcname = os.path.relpath(file_path, repo_dir)
            zipf.write(file_path, arcname)

zip_path
