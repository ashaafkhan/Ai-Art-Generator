# 🎨 AI Art Generator  

A **multi-stage AI-powered art pipeline** that transforms a simple text prompt into a **stylized masterpiece**.  
It enhances your idea using the **Gemini API**, generates a base image with **Stable Diffusion**, and applies **Neural Style Transfer** for a unique artistic finish.  

---

## ✨ Key Features  

- **AI Prompt Enhancer** → Uses **Google’s Gemini API** to turn simple prompts into rich, detailed descriptions optimized for image generation.  
- **Text-to-Image Generation** → Creates a high-quality base image using **Stable Diffusion v1.5**.  
- **Neural Style Transfer** → Applies the artistic style of a famous painting with a **VGG19-based model**, producing a one-of-a-kind artwork.  

---

## ⚙️ How It Works  

The pipeline runs in **three simple stages**:  

1. **Input** → Provide a basic prompt (e.g., *“a teddy bear on a chair”*).  
2. **Enhance & Generate** → The prompt is automatically enhanced, and Stable Diffusion creates a **base image** (`generated.png`).  
3. **Stylize** → Neural Style Transfer is applied, producing a **final artistic version** (`styled_final.png`).  
   - A **side-by-side comparison** (`comparison.png`) is also saved.  

---

## 🚀 Run on Google Colab  

You can run the entire project easily in a **free Google Colab notebook**.  

### Steps  

1. **Open Notebook**  
   - Upload the `.ipynb` file to **Google Drive** and open it with **Google Colaboratory**.  

2. **Get API Key**  
   - Obtain a **Google AI (Gemini) API key** from [Google AI Studio](https://makersuite.google.com/app/apikey).  

3. **Set API Key**  
   - In the last code cell, update this line:  
     ```python
     GEMINI_API_KEY = os.getenv("GEMINI_API_KEY", "your_api_key_here")
     ```  
   - Replace `"your_api_key_here"` with your actual key.  
   - 🔐 *Tip*: For security, store the key in **Colab Secrets** (`GEMINI_API_KEY`).  

4. **Enable GPU**  
   - Go to **Runtime → Change runtime type**.  
   - Select **T4 GPU** and click **Save**.  

5. **Run the Notebook**  
   - Navigate to **Runtime → Run all**.  
   - Wait for model downloads and execution.  

6. **Generate Art**  
   - In the final cell, an input box will appear:  
     ```
     💭 Enter your art prompt:
     ```  
   - Enter your idea and press **Enter**.  
   - Your results (`generated.png`, `styled_final.png`, `comparison.png`) will appear in the file explorer.  

---

✅ Done! You now have a **custom AI-generated artwork** powered by **Gemini + Stable Diffusion + Neural Style Transfer**.  
