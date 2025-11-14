# Level 0: Foundation Setup

**🎯 Goal**: Connect your repository to CloudCannon and verify everything works

**⏱️ Time**: ~15 minutes

**📊 Difficulty**: Beginner

**📹 Video**: [Watch the walkthrough (3:42)](#)

---

## What You'll Build

In this level, you'll:
1. ✅ Set up your local development environment
2. ✅ Connect this repository to CloudCannon
3. ✅ Configure build settings
4. ✅ Preview your site (currently non-editable)
5. ✅ Understand the starting point

By the end, you'll have a working Astro site on CloudCannon—ready to start adding visual editing capabilities.

---

## Why This Matters

Before we can make anything editable, we need a solid foundation:

- **For Developers**: Verify the build pipeline works correctly
- **For Editors**: See what the site looks like before visual editing
- **For Teams**: Establish a shared environment for collaboration

Think of this as Level 0 in a video game—you're learning the controls before the real adventure begins.

---

## Prerequisites

Before starting, ensure you have:

- ✅ A GitHub account
- ✅ A CloudCannon account ([Sign up free](https://cloudcannon.com))
- ✅ Git installed locally
- ✅ Node.js 18+ and pnpm installed
- ✅ A code editor (VS Code recommended)

**Time Check**: If you don't have these yet, budget an extra 15-30 minutes for setup.

---

## Step 1: Fork or Clone the Repository

### Option A: Fork (Recommended)

1. Go to [this repository on GitHub](https://github.com/cleverpixels/astro-visual-editing-labs)
2. Click **Fork** in the top-right corner
3. Choose your GitHub account as the destination
4. Clone your fork locally:

```bash
git clone https://github.com/YOUR-USERNAME/astro-visual-editing-labs.git
cd astro-visual-editing-labs
```

### Option B: Clone Directly

If you just want to follow along without saving your work:

```bash
git clone https://github.com/cleverpixels/astro-visual-editing-labs.git
cd astro-visual-editing-labs
```

---

## Step 2: Local Development Setup

Install dependencies and start the development server:

```bash
# Install dependencies
pnpm install

# Start the dev server
pnpm start
```

**What's happening?**
- `pnpm install` downloads all required packages (Astro, Bookshop, etc.)
- `pnpm start` runs `astro dev`, starting a local server at `http://localhost:4321`

**Expected Output**:
```
🚀 astro v5.1.10 started in 123ms

  ┃ Local    http://localhost:4321/
  ┃ Network  use --host to expose

watching for file changes...
```

### Verify It Works

Open your browser to `http://localhost:4321` and you should see the Astro CloudCannon Starter homepage.

**🎉 Success!** Your local environment is ready.

---

## Step 3: Explore the Project Structure

Take a moment to understand what you're working with:

```
astro-visual-editing-labs/
├── src/
│   ├── components/          # Reusable components
│   │   ├── heroes/          # Hero components
│   │   ├── buttons/         # Button components
│   │   └── text-block/      # Text block component
│   ├── content/             # Content collections
│   │   ├── pages/           # Page content
│   │   └── blog/            # Blog posts
│   ├── layouts/             # Page layouts
│   └── pages/               # Astro pages
├── data/                    # Global data files
│   ├── colors.json          # Color palette
│   ├── icons.json           # Available icons
│   └── navigation.json      # Header/footer data
├── cloudcannon.config.yml   # CloudCannon configuration
├── astro.config.mjs         # Astro configuration
└── package.json             # Dependencies
```

### Key Files to Know

| File | Purpose |
|------|---------|
| `cloudcannon.config.yml` | CloudCannon settings (we'll edit this a lot!) |
| `src/content/pages/index.md` | Homepage content |
| `src/components/heroes/hero/hero.astro` | Hero component (our first edit target) |
| `data/colors.json` | Global color palette |

**💡 Pro Tip**: Open these files in your editor now so you're familiar with them.

---

## Step 4: Connect to CloudCannon

Now let's get your site onto CloudCannon!

### 4.1: Create a New Site

1. Log in to [CloudCannon](https://app.cloudcannon.com)
2. Click **Create Site** or **New Site**
3. Choose **Connect Your Own Files**
4. Select **GitHub** as your source

### 4.2: Authorize GitHub

If this is your first time connecting:
1. Click **Authorize CloudCannon**
2. Grant access to your repositories
3. Select the repository you forked/cloned earlier

### 4.3: Configure Build Settings

CloudCannon will detect that this is an Astro site. Verify these settings:

| Setting | Value |
|---------|-------|
| **Build Command** | `pnpm install && pnpm run build` |
| **Output Directory** | `dist` |
| **Node Version** | `18` or higher |
| **Package Manager** | `pnpm` |

**Example Screenshot**:
```
┌─────────────────────────────────────┐
│ Build Settings                      │
├─────────────────────────────────────┤
│ Build Command:                      │
│ pnpm install && pnpm run build      │
│                                     │
│ Output Directory:                   │
│ dist                                │
│                                     │
│ Environment:                        │
│ Node 18+                            │
└─────────────────────────────────────┘
```

### 4.4: Start the Build

Click **Save & Build** or **Build Site**.

**What's happening?**
CloudCannon is:
1. Cloning your repository
2. Installing dependencies with pnpm
3. Running `astro build` to generate static files
4. Deploying your site to a testing URL

**Expected Time**: 2-5 minutes for the first build

### 4.5: Verify the Build Succeeded

You should see:
- ✅ Green checkmark indicating success
- 🌐 A preview URL (e.g., `https://your-site.cloudvent.net`)
- 📊 Build logs showing no errors

**🎉 Success!** Your site is live on CloudCannon.

---

## Step 5: Explore the Non-Editable Site

Click on your preview URL and explore the site. Try clicking on:
- The hero heading
- The hero image
- The buttons
- Text content

**What you'll notice**: Nothing is editable yet! 😅

This is expected—we haven't added any visual editing bindings. But don't worry, that's what Levels 1-7 are all about.

### Take a Screenshot

Capture the current state of your homepage. You'll compare this to the fully editable version at the end.

**Save it as**: `screenshot-level-0-before.png`

---

## Step 6: Understand What's Already Configured

Open `cloudcannon.config.yml` in your editor. Let's understand what's already set up:

### Collections

```yaml
collections_config:
  pages:
    path: src/content/pages
    _enabled_editors:
      - visual      # ← Visual editor is enabled!
```

**What this means**: Page files can be opened in CloudCannon's Visual Editor, but individual elements aren't editable yet.

### Inputs

```yaml
_inputs:
  title:
    type: text
    comment: Controls the metadata title for the page.
```

**What this means**: Input configurations define how fields appear in CloudCannon's Data Editor. We'll use these patterns for visual editing too.

### Data Files

```yaml
data_config:
  icons:
    path: data/icons.json
  colors:
    path: data/colors.json
```

**What this means**: Global data files are accessible throughout the site. We'll use these for color pickers and icon selectors.

---

## Step 7: Open the Visual Editor

In CloudCannon:
1. Navigate to **Collections** → **Pages**
2. Click on **Home** (index.md)
3. Switch to the **Visual** editor tab

**What you'll see**:
- A preview of your homepage
- No editable regions (yet!)
- The structure is there, but nothing responds to clicks

**This is normal!** We haven't added any `data-cms-bind` attributes yet. That's coming in Level 1.

---

## Understanding the Starting Point

Let's look at the hero component as it exists now:

**File**: `src/components/heroes/hero/hero.astro`

```astro
---
const { background_color, heading, subheading, image, buttons } = Astro.props;
---

<section style={`background-color: ${background_color};`}>
  <div class="hero-container">
    <div class="content">
      <h1 class="heading">
        {heading.heading_text}
      </h1>
      <div class="subheading-text" style={`color: ${subheading.color};`}>
        <Markdown content={subheading.text_content} />
      </div>
      <!-- ... buttons ... -->
    </div>
    <Picture src={imageSrc} alt={image.alt_text} />
  </div>
</section>
```

**Notice**: This is standard Astro component code. There are no CloudCannon-specific attributes yet.

**In Level 1**, we'll add `data-cms-bind` to make the heading editable.
**In Level 2**, we'll make the image editable.
**In Level 3**, we'll make the buttons array editable.

---

## What's Next?

You've completed the foundation! Here's what you've accomplished:

✅ Set up local development environment
✅ Connected repository to CloudCannon
✅ Verified build succeeds
✅ Explored the site structure
✅ Understood the starting point
✅ Opened the Visual Editor (even though nothing's editable yet)

### Your Checklist

- [ ] Site builds successfully on CloudCannon
- [ ] You can view your site at the preview URL
- [ ] You can open pages in the Visual Editor
- [ ] You understand the project structure
- [ ] You've taken a "before" screenshot

---

## 🎓 Level 0 Quiz

Test your understanding:

1. **What file configures CloudCannon settings?**
   <details>
   <summary>Show Answer</summary>
   `cloudcannon.config.yml`
   </details>

2. **What command builds the Astro site?**
   <details>
   <summary>Show Answer</summary>
   `pnpm run build` or `astro build`
   </details>

3. **Where is the homepage content stored?**
   <details>
   <summary>Show Answer</summary>
   `src/content/pages/index.md`
   </details>

4. **Why can't you edit anything in the Visual Editor yet?**
   <details>
   <summary>Show Answer</summary>
   We haven't added `data-cms-bind` attributes to make elements editable
   </details>

---

## 🐛 Troubleshooting

### Build Failed on CloudCannon

**Problem**: Build shows errors in the logs

**Solutions**:
1. Check that Node version is 18+
2. Verify `pnpm` is selected as package manager
3. Review build logs for specific error messages
4. Ensure all dependencies are in `package.json`

### Can't See Visual Editor Tab

**Problem**: Only see "Content" and "Data" editors

**Solutions**:
1. Verify `_enabled_editors: [visual]` is set in `cloudcannon.config.yml`
2. Rebuild your site
3. Make sure the file is in a configured collection

### Local Dev Server Won't Start

**Problem**: `pnpm start` shows errors

**Solutions**:
1. Delete `node_modules` and run `pnpm install` again
2. Check Node version: `node --version` (should be 18+)
3. Verify pnpm is installed: `pnpm --version`
4. Check for port conflicts (4321 already in use)

---

## 📚 Additional Resources

- [CloudCannon Getting Started Guide](https://cloudcannon.com/documentation/guides/getting-started/)
- [Astro Documentation](https://docs.astro.build)
- [CloudCannon Build Configuration](https://cloudcannon.com/documentation/articles/configuring-your-build/)
- [Astro on CloudCannon Guide](https://cloudcannon.com/documentation/guides/astro-starter-guide/)

---

## 🎯 Challenge: Explore the Code

Before moving to Level 1, familiarize yourself with the codebase:

### Task 1: Find the Hero Component
Locate the hero component file and identify:
- Where props are defined
- How the heading is rendered
- Where the image is displayed

### Task 2: Find the Page Content
Open `src/content/pages/index.md` and:
- Identify the hero block configuration
- Note how heading text is set
- See how image paths are defined

### Task 3: Review the Config
Open `cloudcannon.config.yml` and:
- Find the pages collection configuration
- Look at the input definitions
- Understand the data file setup

**No code changes needed—just exploration!**

---

## ✨ Achievement Unlocked

🎯 **Foundation Builder**

You've completed Level 0! You now have:
- A working local development environment
- A CloudCannon-connected repository
- A deployed site with a preview URL
- Understanding of the project structure

### Share Your Progress

Tweet your achievement:
```
Just completed Level 0 of the CloudCannon Visual Editing tutorial! 
Setting up the foundation for visual editing superpowers 🚀

#CloudCannonVisualEditing #AstroBuild
```

---

## 🚀 Ready for Level 1?

Now that your foundation is solid, let's make your first elements editable!

### [👉 Continue to Level 1: Text Editing](./level-1-text-editing.md)

In Level 1, you'll learn to:
- Add `data-cms-bind` attributes
- Enable inline text editing
- Configure rich text options
- See your first visual editing in action

**Time**: ~30 minutes

---

## 📝 Notes

Use this space to track your progress:

```
Start Time: _______________
End Time:   _______________
Duration:   _______________

Preview URL: _______________________________

Issues Encountered:
- 
- 
- 

Questions:
- 
- 
- 

Next Steps:
- [ ] Level 1: Text Editing
```

---

**Tutorial Navigation**:
[← Back to Tutorial Home](./README.md) | [Level 1: Text Editing →](./level-1-text-editing.md)
