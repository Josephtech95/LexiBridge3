LexiBridge v3 Online PWA - GitHub Pages

1. Extract ZIP. Upload all files and folders to the root of your GitHub repository. Preserve .github/workflows/cedict.yml and lexi_build/build_cedict.py.
2. GitHub repository > Settings > Pages > Deploy from branch > main > /(root) > Save.
3. GitHub repository > Actions > Build CC-CEDICT data > Run workflow. Wait until the workflow succeeds and commits the cedict/*.json data files. Repository Actions permissions must allow GitHub Actions to create commits; if blocked, enable read/write workflow permissions under Settings > Actions > General.
4. Wait for GitHub Pages to republish. Open https://YOURNAME.github.io/REPOSITORY/ and refresh.
5. Search English words such as repeatability, deviation, alignment. Requires Internet and Free Dictionary API availability.
6. Search Chinese words such as 重复性, 偏差, 对位. Chinese dictionary works after step 3 and can be cached in browser.
7. Email Editor > select Chinese editing mode > paste text > Edit with Copilot > paste copied prompt into Copilot Chat.

LIMITATIONS: Chinese CC-CEDICT supplies Chinese headwords, numbered pinyin and English glosses; it does not supply Vietnamese meanings or full trilingual example sentences. English Free Dictionary API returns English definitions and examples only when available. Vietnamese direct lookup is not yet implemented. No unrestricted AI rewriting inside the PWA; Copilot opens separately. Legacy four-word demo remains visible below online results. API availability, GitHub Actions permissions, and GitHub Pages deployment are external and were not end-to-end tested here.

DATA CREDIT: CC-CEDICT by MDBG and contributors, CC BY-SA 4.0: https://www.mdbg.net/chinese/dictionary?page=cc-cedict . Free Dictionary API: https://dictionaryapi.dev/ . Cambridge links are external references, not copied content.
