🎨 AI Art Generator
This project is a multi-stage AI Art Generator that transforms a simple text prompt into a stylized masterpiece. It enhances your initial idea using the Gemini API, generates a high-quality base image with Stable Diffusion, and then applies an artistic neural style transfer to create a unique final image.

## Key Features
✨ AI Prompt Enhancer: Uses Google's Gemini API to turn basic prompts into rich, detailed descriptions suitable for AI image generation.

🖼️ Text-to-Image Generation: Leverages the powerful Stable Diffusion v1.5 model to create a base image from the enhanced prompt.

🎭 Neural Style Transfer: Applies the artistic style of a famous painting to the generated image using a VGG19-based model, creating a unique final piece.

## How It Works
The project follows a simple three-step pipeline:

Input: You provide a simple prompt (e.g., "a teddy bear on a chair").

Enhance & Generate: The prompt is automatically enhanced for detail, and Stable Diffusion creates a base image (generated.png).

Stylize: Neural Style Transfer is applied to the generated image, creating a final artistic version (styled_final.png). The script also saves a side-by-side comparison (comparison.png).

## How to Run in Google Colab
You can easily run this entire project in a free Google Colab notebook.

Open in Colab: Upload the .ipynb file to your Google Drive and open it with Google Colaboratory.

Get API Key: You'll need a Google AI (Gemini) API key. You can get one for free from Google AI Studio.

Set API Key: In the last code cell, find this line:

GEMINI_API_KEY = os.getenv("GEMINI_API_KEY", "AIzaSyC38sUGvasn8QDBoMAvzkHt7H0jrRdCoGo")
Replace the placeholder key ("AIzaSyC...") with your actual Gemini API key.

Pro Tip: For better security, use Colab's "Secrets" feature (click the 🔑 icon on the left sidebar) to store your API key. Name the secret GEMINI_API_KEY.

Set Hardware Accelerator:

Navigate to Runtime → Change runtime type.

Select T4 GPU from the dropdown menu and click Save. This is crucial for performance.

Run the Notebook:

Navigate to Runtime → Run all.

Wait for all the cells to execute and the models to download.

Scroll to the output of the final cell. An input box will appear asking: 💭 Enter your art prompt:. Type your idea and press Enter.

Done! ✅ The script will execute the full pipeline. You can find the output images (generated.png, styled_final.png, and comparison.png) in the file explorer on the left sidebar.
