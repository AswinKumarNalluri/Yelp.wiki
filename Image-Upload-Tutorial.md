# How to Upload Images to GitHub Wiki

## Supported File Types
GitHub Wiki supports: **GIF, JPEG, JPG, MOV, MP4, PNG, SVG, WEBM, WEBP**

## Method 1: Direct Upload to Wiki (Easiest)

### Steps:
1. Click the **'Add image'** button in the toolbar (inserts `![alt](url)` template)
2. Use the **'Attach files'** area at the bottom of the editor
3. Drag & drop your image OR click to browse and select it
4. GitHub will automatically upload and generate a URL
5. The image link will be inserted into your wiki content

### Syntax:
```
![Description of image](generated-url-from-github)
```

## Method 2: Upload to Repository First

### Steps:
1. Navigate to your repository's main **Code** tab
2. Click **'Add file'** > **'Upload files'**
3. Create/navigate to an 'images' or 'assets' folder
4. Upload your image file(s)
5. Commit the changes
6. Open the uploaded image and click **'Raw'** to get the direct URL
7. Copy the raw URL (format: `https://raw.githubusercontent.com/username/repo/branch/path/image.png`)
8. Use this URL in your wiki

### Syntax:
```
![Description](https://raw.githubusercontent.com/AswinKumarNalluri/Yelp/main/images/your-image.png)
```

## Pro Tips:
- Use descriptive alt text for accessibility
- Organize images in a dedicated folder
- Use relative sizing with HTML if needed: `<img src="url" width="500">`
- Preview your changes before saving