---
layout: page
permalink: /
---
<script src="https://cdnjs.cloudflare.com/ajax/libs/ethers/6.13.2/ethers.umd.min.js"></script>

<style>
html {
  scrollbar-gutter: stable;
}
.hidden {
  display: none !important;
}
.upload-workspace {
  width: 100%;
  box-sizing: border-box;
  color: #fff;
}

.gallery-console-top-wrapper {
  width: 100%;
  max-width: 100%;
  margin: 20px auto 0 auto;
  box-sizing: border-box;
  color: #fff;
}

.gallery-stage-box {
  background-image: url('/assets/background.webp') !important;
  background-repeat: repeat !important;
  border: 1px solid #ff4d4d;
  border-radius: 8px;
  padding: 15px;
  text-align: center;
  box-sizing: border-box;
}

.gallery-stage-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 8px;
  flex-wrap: wrap;
}

.mobile-toggle-label {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: #fff;
  cursor: pointer;
  user-select: none;
  background: rgba(0, 0, 0, 0.55);
  padding: 4px 10px;
  border-radius: 4px;
  border: 1px solid rgba(255, 77, 77, 0.6);
}

.fullscreen-btn {
  font-size: 12px;
  color: #fff;
  cursor: pointer;
  background: rgba(0, 0, 0, 0.55);
  padding: 4px 10px;
  border-radius: 4px;
  border: 1px solid rgba(255, 77, 77, 0.6);
}

#gallery-canvas {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
  background: rgba(0, 0, 0, 0.75);
  border: 1px solid rgba(255, 77, 77, 0.45);
  border-radius: 4px;
  outline: none;
  touch-action: none;
}

#gallery-canvas:fullscreen {
  width: 100vw;
  height: 100vh;
  max-width: 100vw;
  max-height: 100vh;
  aspect-ratio: auto;
  border: none;
  border-radius: 0;
}

.web3-gate-wrapper {
  width: 100%;
  box-sizing: border-box;
}

.upload-card {
  background-image: url('/assets/background.webp') !important;
  background-repeat: repeat !important;
  border: 1px solid #ff4d4d;
  border-radius: 8px;
  padding: 25px;
  color: #fff;
  width: 100%;
  max-width: 100%;
  margin: 20px auto;
  box-sizing: border-box;
}

.upload-dropzone {
  border: 2px dashed #ff4d4d;
  border-radius: 6px;
  padding: 30px;
  text-align: center;
  cursor: pointer;
  background: rgba(0, 0, 0, 0.2);
  margin-bottom: 20px;
  transition: background 0.2s ease;
}

.upload-dropzone.drag-over {
  background: rgba(255, 77, 77, 0.2);
}

.image-preview-card {
  background: rgba(0, 0, 0, 0.4);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 6px;
  padding: 15px;
  margin-bottom: 15px;
  display: flex;
  gap: 15px;
  align-items: center;
}

.image-preview-card img {
  width: 100px;
  height: 100px;
  object-fit: cover;
  border-radius: 4px;
  flex-shrink: 0;
}

.form-fields {
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex-grow: 1;
  min-width: 0;
}

.dimensions-row {
  display: flex;
  gap: 10px;
  align-items: center;
  flex-wrap: wrap;
}

.form-fields input {
  background: rgba(0, 0, 0, 0.5);
  border: 1px solid #ff4d4d;
  color: #fff;
  padding: 8px;
  border-radius: 4px;
  font-family: inherit;
  box-sizing: border-box;
}

.file-size-tag {
  font-size: 0.8em;
  color: #34d399;
  margin-top: 2px;
}

.status-msg {
  margin-top: 15px;
  font-weight: bold;
  color: #34d399;
  text-align: center;
}

.existing-nfts-section {
  margin-top: 35px;
  border-top: 1px dashed rgba(255, 77, 77, 0.4);
  padding-top: 20px;
}

.existing-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 15px;
  margin-top: 15px;
}

.nft-item-card {
  background: rgba(0, 0, 0, 0.5);
  border: 1px solid rgba(255, 77, 77, 0.4);
  border-radius: 6px;
  padding: 10px;
  text-align: center;
  position: relative;
}

.nft-item-card.minted-on-chain {
  border: 2px solid #34d399 !important;
  background: rgba(16, 185, 129, 0.1) !important;
}

.nft-item-card img {
  width: 100%;
  height: 140px;
  object-fit: cover;
  border-radius: 4px;
  margin-bottom: 8px;
}

.nft-checkbox {
  position: absolute;
  top: 14px;
  left: 14px;
  transform: scale(1.3);
  cursor: pointer;
}

.nft-item-card .title {
  font-weight: bold;
  font-size: 0.9em;
  color: #fff;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.nft-item-card .dims {
  font-size: 0.8em;
  color: #aaa;
  margin-top: 4px;
}

.mint-badge {
  font-size: 0.75em;
  background: #34d399;
  color: #000;
  padding: 2px 6px;
  border-radius: 4px;
  font-weight: bold;
  margin-top: 4px;
  display: inline-block;
}

.mint-price-input {
  margin-top: 6px;
  width: 90%;
  background: rgba(0, 0, 0, 0.7);
  border: 1px solid #34d399;
  color: #fff;
  padding: 4px;
  border-radius: 4px;
  font-size: 0.85em;
  text-align: center;
  box-sizing: border-box;
}

.action-buttons-row {
  display: flex;
  gap: 10px;
  margin-top: 15px;
  flex-wrap: wrap;
}

@media (min-width: 769px) {
  .upload-workspace {
    width: 100vw;
    max-width: 100vw;
    margin-left: calc(50% - 50vw);
    margin-right: calc(50% - 50vw);
    margin-top: 20px;
    margin-bottom: 40px;
    padding-left: calc(20px + 1.5cm);
    padding-right: calc(20px + 1.5cm);
    box-sizing: border-box;
  }

  .gallery-console-top-wrapper {
    width: 100%;
    max-width: 100%;
    margin: 0 0 20px 0;
    box-sizing: border-box;
  }

  .web3-gate-wrapper {
    width: 100%;
    max-width: 100%;
    margin: 0;
    box-sizing: border-box;
  }

  .upload-card {
    width: 100%;
    max-width: 100%;
    margin: 0;
    box-sizing: border-box;
  }
}
</style>

<div class="upload-workspace">
  <div class="gallery-console-top-wrapper">
    <div class="gallery-stage-box">
      <div class="gallery-stage-header">
        <div id="gallery-status" style="font-size: 0.85em; color: #aaa;">
          Initializing gallery...
        </div>
        <div style="display: flex; align-items: center; gap: 8px;">
          <label class="mobile-toggle-label">
            <input type="checkbox" id="toggle-mobile-controls">
            <span>Mobile controls</span>
          </label>
          <button type="button" id="btn-gallery-fullscreen" class="fullscreen-btn">
            Fullscreen
          </button>
        </div>
      </div>
      <canvas id="gallery-canvas" tabindex="0"></canvas>
    </div>
  </div>

  <div class="web3-gate-wrapper">
    <div class="upload-card">
      <div style="text-align:center; margin-bottom: 15px; font-size: 0.9em; color: #aaa;">
        Download current version of gallery client at
        <a href="https://demidmorozov.itch.io/sphere-gallery" target="_blank" rel="noopener noreferrer" style="color: #ff4d4d; font-weight: bold; text-decoration: underline;">
  https://demidmorozov.itch.io/sphere-gallery
</a>
      </div>

      <div id="upload-auth-status" class="status-lock-notice" style="text-align:center; margin-bottom:15px;">
        Log in and connect wallet to upload
      </div>

      <div id="upload-main-area" class="hidden">
        <div class="upload-dropzone" id="dropzone">
          <i class="bi bi-cloud-arrow-up" style="font-size:2rem; color:#ff4d4d;"></i>
          <p>Click or drag new images here (Batch Upload &amp; Auto-Compress to &lt;300 KB)</p>
          <input type="file" id="file-input" multiple accept="image/*" class="hidden">
        </div>

        <div id="preview-list"></div>

        <button id="btn-submit-pinata" class="btn-submit" style="display:none; width: 100%; padding: 12px; margin-top: 15px; background: #ff4d4d; color: #fff; border: none; border-radius: 4px; font-weight: bold; cursor: pointer;">
          Upload
        </button>

        <div id="upload-loader" class="status-msg"></div>

        <div class="existing-nfts-section">
          <h3 style="color:#ff4d4d; margin-bottom: 5px;">Your Uploaded Works</h3>
          <div id="existing-nfts-status" style="font-size: 0.85em; color: #aaa;">Loading existing works...</div>
          <div id="existing-nfts-grid" class="existing-grid"></div>

          <div class="action-buttons-row">
            <button id="btn-mint-selected" style="display:none; padding: 8px 16px; background: #10b981; color: #fff; border: none; border-radius: 4px; font-weight: bold; cursor: pointer;">
              Mint to chain
            </button>
            <button id="btn-delete-selected" style="display:none; padding: 8px 16px; background: #b91c1c; color: #fff; border: none; border-radius: 4px; font-weight: bold; cursor: pointer;">
              Delete selected
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
(function () {
  "use strict";

  var GALLERY_BASE = "/assets/";
  var canvasEl = document.getElementById("gallery-canvas");
  var statusEl = document.getElementById("gallery-status");
  var mobileToggle = document.getElementById("toggle-mobile-controls");
  var fullscreenBtn = document.getElementById("btn-gallery-fullscreen");

  window.__mobileControlsEnabled = false;

  function syncMobileToggleToWasm() {
    var enabled = !!(mobileToggle && mobileToggle.checked);
    window.__mobileControlsEnabled = enabled;
    if (window.Module && typeof window.Module._set_mobile_controls === "function") {
      window.Module._set_mobile_controls(enabled ? 1 : 0);
    }
  }

  if (mobileToggle) {
    mobileToggle.addEventListener("change", syncMobileToggleToWasm);
  }

  function updatePageScrollLock() {
    var active =
      document.activeElement === canvasEl ||
      document.pointerLockElement === canvasEl;
    document.documentElement.style.overflow = active ? "hidden" : "";
    document.body.style.overflow = active ? "hidden" : "";
  }

  if (canvasEl) {
    canvasEl.addEventListener("pointerdown", function () {
      canvasEl.focus({ preventScroll: true });
      updatePageScrollLock();
    });
    canvasEl.addEventListener("focus", updatePageScrollLock);
    canvasEl.addEventListener("blur", updatePageScrollLock);
  }

  document.addEventListener("pointerlockchange", updatePageScrollLock);

  if (fullscreenBtn) {
    fullscreenBtn.addEventListener("click", async function () {
      try {
        if (!document.fullscreenElement) {
          await canvasEl.requestFullscreen();
          canvasEl.focus({ preventScroll: true });
        } else {
          await document.exitFullscreen();
        }
      } catch (err) {
        console.warn("Fullscreen error:", err);
      }
    });
  }

  document.addEventListener("fullscreenchange", function () {
    var isFs = document.fullscreenElement === canvasEl;
    if (fullscreenBtn) {
      fullscreenBtn.textContent = isFs ? "Exit Fullscreen" : "Fullscreen";
    }
    updatePageScrollLock();
  });

  window.Module = window.Module || {};
  Module.canvas = canvasEl;
  Module.locateFile = function (path) {
    return GALLERY_BASE + path;
  };
  Module.setStatus = function (text) {
    if (statusEl) {
      statusEl.textContent = text || "Gallery ready";
    }
  };

  var prevOnRuntimeInitialized = Module.onRuntimeInitialized;
  Module.onRuntimeInitialized = function () {
    syncMobileToggleToWasm();
    if (typeof prevOnRuntimeInitialized === "function") {
      prevOnRuntimeInitialized();
    }
  };

  if (!window._indexJsLoaded) {
    window._indexJsLoaded = true;
    var script = document.createElement("script");
    script.src = GALLERY_BASE + "index.js";
    script.async = true;
    script.onerror = function () {
      if (statusEl) statusEl.textContent = "Failed to load /assets/index.js";
    };
    document.body.appendChild(script);
  }
})();
</script>

<script>
(function () {
  "use strict";

  var WORKER_URL = "https://throbbing-silence-679f.fgfg57468.workers.dev";
  var FACTORY_CONTRACT_ADDRESS = "0x236db242C45936BaF56A4fD47a93c452c9484368";
  var RPC_URL = "https://polygon-mainnet.g.alchemy.com/v2/TMbYtqLMNx-j6CT-UU6mM";

  var FACTORY_ABI = [
    "function batchMintAndList(string[] calldata _names, string[] calldata _tokenURIs, uint256[] calldata _prices) external",
    "function walletCreatorTokensForSale(address _creator) external view returns (uint256[] memory)",
    "function getNFTDetails(uint256 tokenId) external view returns (string memory nftName, string memory uri, uint256 price, address creator, address owner, bool isForSale)",
    "event NFTMinted(uint256 indexed tokenId, address indexed creator, string name, uint256 price, string tokenURI)"
  ];

  var processedImages = [];
  window.lastKnownFolderCid = null;
  var isFetchingNFTs = false;
  var isUploading = false;

  function escapeHtml(str) {
    return String(str == null ? "" : str)
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;")
      .replace(/'/g, "&#39;");
  }

  function workerRequest(url, options) {
    options = options || {};
    var method = options.method || "GET";
    var body = options.body || null;
    var headers = options.headers || {};

    return new Promise(function (resolve, reject) {
      var xhr = new XMLHttpRequest();
      xhr.open(method, url, true);
      for (var key in headers) {
        if (headers.hasOwnProperty(key)) {
          xhr.setRequestHeader(key, headers[key]);
        }
      }
      xhr.onload = function () {
        resolve({
          ok: xhr.status >= 200 && xhr.status < 300,
          status: xhr.status,
          statusText: xhr.statusText,
          text: xhr.responseText || ""
        });
      };
      xhr.onerror = function () {
        reject(new Error("Network/CORS error while contacting server"));
      };
      xhr.ontimeout = function () {
        reject(new Error("Request timed out"));
      };
      xhr.send(body);
    });
  }

  function generateRandomHash() {
    var array = new Uint8Array(8);
    crypto.getRandomValues(array);
    return Array.from(array, function (byte) {
      return byte.toString(16).padStart(2, "0");
    }).join("");
  }

  function getCurrentUser() {
    return (
      localStorage.getItem("app_currentUser") ||
      localStorage.getItem("currentUser") ||
      ""
    );
  }

  function getLinkedWallet() {
    return (
      localStorage.getItem("app_linkedWallet") ||
      localStorage.getItem("linkedWallet") ||
      ""
    );
  }

  function updateAuthUI(username, wallet) {
    var statusDiv = document.getElementById("upload-auth-status");
    var mainArea = document.getElementById("upload-main-area");
    if (!statusDiv || !mainArea) return;

    if (username && wallet) {
      statusDiv.className = "status-unlock-notice";
      statusDiv.innerText =
        "Author: " + username +
        " | Wallet: " + wallet.substring(0, 6) + "..." +
        wallet.substring(wallet.length - 4);
      mainArea.classList.remove("hidden");
      loadExistingNFTs(username, wallet);
    } else {
      statusDiv.className = "status-lock-notice";
      statusDiv.innerText = "Please log in and connect your wallet in the top menu.";
      mainArea.classList.add("hidden");
    }
  }

  function checkAuth() {
    updateAuthUI(getCurrentUser(), getLinkedWallet());
  }

  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", checkAuth);
  } else {
    checkAuth();
  }

  window.addEventListener("user_auth_status", function (e) {
    var detail = e.detail || {};
    var username = detail.username || getCurrentUser();
    var wallet = detail.wallet || getLinkedWallet();
    updateAuthUI(username, wallet);
  });

  window.loadExistingNFTs = async function (username, walletAddress, force) {
    var statusEl2 = document.getElementById("existing-nfts-status");
    var gridEl = document.getElementById("existing-nfts-grid");
    if (!statusEl2 || !gridEl) return;
    if (isFetchingNFTs && !force) return;

    try {
      isFetchingNFTs = true;
      statusEl2.innerText = "Fetching your items from Server...";

      var res = await workerRequest(
        WORKER_URL +
          "/get-user-nfts?username=" +
          encodeURIComponent(username) +
          "&t=" +
          Date.now(),
        { method: "GET" }
      );
      if (!res.ok) throw new Error("Failed to load user NFTs (HTTP " + res.status + ")");

      var data = JSON.parse(res.text);
      gridEl.innerHTML = "";

      if (!data.folderCid || !data.images || data.images.length === 0) {
        statusEl2.innerText = "No uploaded items found.";
        window.lastKnownFolderCid = null;
        toggleSubmitButtonVisibility();
        return;
      }

      window.lastKnownFolderCid = data.folderCid;
      var currentFolder = data.folderCid;

      var mintedTokensMap = new Map();
      try {
        var provider = new ethers.JsonRpcProvider(RPC_URL);
        var factoryContract = new ethers.Contract(
          FACTORY_CONTRACT_ADDRESS,
          FACTORY_ABI,
          provider
        );
        var activeIds = await factoryContract.walletCreatorTokensForSale(walletAddress);

        for (var i = 0; i < activeIds.length; i++) {
          var tokenId = activeIds[i];
          try {
            var details = await factoryContract.getNFTDetails(tokenId);
            var rawUri = String(details.uri || "").trim();
            var normUri = rawUri.toLowerCase();
            if (normUri.indexOf("//") !== -1) {
              normUri = normUri.split("//").pop();
            }
            mintedTokensMap.set(normUri, {
              tokenId: tokenId.toString(),
              price: ethers.formatUnits(details.price, 6)
            });
          } catch (tokenErr) {
            console.warn("Error reading token " + tokenId + ":", tokenErr);
          }
        }
      } catch (chainErr) {
        console.warn("Could not fetch on-chain state:", chainErr);
      }

      var uniqueMap = new Map();
      if (data.images && Array.isArray(data.images)) {
        data.images.forEach(function (img) {
          var pureFileName = (img.fileName || "").split("/").pop();
          var lowerName = pureFileName.toLowerCase();
          if (
            !lowerName ||
            lowerName.indexOf("meta") !== -1 ||
            lowerName.slice(-5) === ".json"
          ) {
            return;
          }

          if (!uniqueMap.has(lowerName)) {
            var baseFileName =
              pureFileName.substring(0, pureFileName.lastIndexOf(".")) ||
              pureFileName;
            var lowerMetaName = (baseFileName + "_metadata.json").toLowerCase();
            var folderMetaPath = (
              currentFolder +
              "/" +
              baseFileName +
              "_metadata.json"
            ).toLowerCase();

            var isMinted = false;
            var tokenData = null;
            var fullWorkerPath = (
              WORKER_URL +
              "/get-file?path=" +
              currentFolder +
              "/" +
              pureFileName
            ).toLowerCase();

            mintedTokensMap.forEach(function (info, onChainUri) {
              if (
                onChainUri.indexOf(folderMetaPath) !== -1 ||
                onChainUri.indexOf(lowerMetaName) !== -1 ||
                onChainUri.indexOf(lowerName) !== -1 ||
                onChainUri.indexOf(fullWorkerPath) !== -1
              ) {
                isMinted = true;
                tokenData = info;
              }
            });

            uniqueMap.set(lowerName, {
              title: img.title ? img.title.trim() : "",
              fileName: pureFileName,
              width: img.width,
              height: img.height,
              folderCid: currentFolder,
              url:
                WORKER_URL +
                "/get-file?path=" +
                currentFolder +
                "/" +
                pureFileName +
                "&t=" +
                Date.now(),
              isMinted: isMinted,
              tokenData: tokenData
            });
          }
        });
      }

      var uniqueImages = Array.from(uniqueMap.values());
      statusEl2.innerText =
        "Collection path: " + currentFolder +
        " (Total works: " + uniqueImages.length + ")";

      uniqueImages.forEach(function (img) {
        var card = document.createElement("div");
        card.className =
          "nft-item-card" + (img.isMinted ? " minted-on-chain" : "");
        card.dataset.title = img.title;
        card.dataset.filename = img.fileName;
        card.dataset.width = img.width;
        card.dataset.height = img.height;
        card.dataset.foldercid = img.folderCid;
        card.dataset.isminted = img.isMinted ? "true" : "false";

        var safeTitle = escapeHtml(img.title);
        var safeUrl = escapeHtml(img.url);

        var badgeHtml =
          img.isMinted && img.tokenData
            ? '<div class="mint-badge">&#10003; Minted (#' +
              escapeHtml(img.tokenData.tokenId) + " &middot; " +
              escapeHtml(img.tokenData.price) + " USDT)</div>"
            : "";

        var priceInputHtml = img.isMinted
          ? ""
          : '<input type="number" step="0.01" min="0.01" value="1.0" class="mint-price-input" placeholder="Price in USDT" title="Set price in USDT">';

        card.innerHTML =
          '<input type="checkbox" class="nft-checkbox">' +
          '<a href="' + safeUrl + '" target="_blank" rel="noopener noreferrer">' +
          '<img src="' + safeUrl + '" alt="' + safeTitle + '" loading="lazy">' +
          "</a>" +
          '<div class="title" title="' + safeTitle + '">' + safeTitle + "</div>" +
          '<div class="dims">' + escapeHtml(img.width) + " x " + escapeHtml(img.height) + " cm</div>" +
          badgeHtml +
          priceInputHtml;

        gridEl.appendChild(card);
      });

      gridEl.querySelectorAll(".nft-checkbox").forEach(function (cb) {
        cb.addEventListener("change", window.toggleDeleteButton);
      });

      toggleSubmitButtonVisibility();
      window.toggleDeleteButton();
    } catch (err) {
      statusEl2.innerText = "Error loading works: " + err.message;
    } finally {
      isFetchingNFTs = false;
    }
  };

  var dropzone = document.getElementById("dropzone");
  var fileInput = document.getElementById("file-input");

  if (dropzone && fileInput) {
    dropzone.addEventListener("click", function () {
      fileInput.click();
    });

    dropzone.addEventListener("dragover", function (e) {
      e.preventDefault();
      dropzone.classList.add("drag-over");
    });

    dropzone.addEventListener("dragleave", function (e) {
      e.preventDefault();
      dropzone.classList.remove("drag-over");
    });

    dropzone.addEventListener("drop", function (e) {
      e.preventDefault();
      dropzone.classList.remove("drag-over");
      if (e.dataTransfer && e.dataTransfer.files.length > 0) {
        processFileList(Array.from(e.dataTransfer.files));
      }
    });

    fileInput.addEventListener("change", function (e) {
      processFileList(Array.from(e.target.files));
      fileInput.value = "";
    });
  }

  async function compressToMax300KB(canvas) {
    var quality = 0.85;
    var blob = await new Promise(function (resolve) {
      canvas.toBlob(resolve, "image/jpeg", quality);
    });
    if (!blob) return null;

    var maxSize = 300 * 1024;

    while (blob.size > maxSize && quality > 0.2) {
      quality -= 0.1;
      blob = await new Promise(function (resolve) {
        canvas.toBlob(resolve, "image/jpeg", quality);
      });
      if (!blob) return null;
    }

    if (blob.size > maxSize) {
      var scale = 0.9;
      var tempCanvas = document.createElement("canvas");
      var ctx = tempCanvas.getContext("2d");

      while (blob.size > maxSize && scale > 0.2) {
        tempCanvas.width = Math.round(canvas.width * scale);
        tempCanvas.height = Math.round(canvas.height * scale);
        ctx.drawImage(canvas, 0, 0, tempCanvas.width, tempCanvas.height);
        blob = await new Promise(function (resolve) {
          tempCanvas.toBlob(resolve, "image/jpeg", 0.7);
        });
        if (!blob) return null;
        scale -= 0.15;
      }
    }

    return blob;
  }

  function processFileList(files) {
    if (!files.length) return;

    files.forEach(function (file) {
      if (!file.type.startsWith("image/")) return;

      var reader = new FileReader();

      reader.onload = function (e) {
        var img = new Image();

        img.onload = async function () {
          var canvas = document.createElement("canvas");
          canvas.width = img.width;
          canvas.height = img.height;
          var ctx = canvas.getContext("2d");
          ctx.drawImage(img, 0, 0);

          var blob = await compressToMax300KB(canvas);
          if (!blob) {
            console.warn("Compression failed for " + file.name);
            return;
          }

          var widthCm = 50;
          var heightCm = parseFloat(
            (50 * (img.height / img.width)).toFixed(1)
          );
          var sizeKb = (blob.size / 1024).toFixed(1);
          var baseTitle = file.name.replace(/\.[^/.]+$/, "").trim();

          var item = {
            id: "img_" + Math.random().toString(36).substr(2, 9),
            blob: blob,
            sizeKb: sizeKb,
            originalName: file.name,
            title: baseTitle,
            widthCm: widthCm,
            heightCm: heightCm,
            dataUrl: URL.createObjectURL(blob)
          };

          processedImages.push(item);
          renderPreviews();
        };

        img.src = e.target.result;
      };

      reader.readAsDataURL(file);
    });
  }

  function renderPreviews() {
    var container = document.getElementById("preview-list");
    if (!container) return;

    container.innerHTML = "";

    processedImages.forEach(function (item, idx) {
      var card = document.createElement("div");
      card.className = "image-preview-card";

      var safeTitle = escapeHtml(item.title);

      card.innerHTML =
        '<img src="' + escapeHtml(item.dataUrl) + '" alt="Preview">' +
        '<div class="form-fields">' +
        '<input type="text" class="input-title" data-idx="' + idx + '" value="' + safeTitle + '" placeholder="Artwork Title">' +
        '<div class="dimensions-row">' +
        '<input type="number" class="input-w" data-idx="' + idx + '" value="' + item.widthCm + '" step="0.5" style="width: 80px;">' +
        "<span>&times;</span>" +
        '<input type="number" class="input-h" data-idx="' + idx + '" value="' + item.heightCm + '" step="0.5" style="width: 80px;">' +
        "<span>cm</span>" +
        '<button type="button" class="btn-remove" data-idx="' + idx + '" style="background:#b91c1c; color:#fff; border:none; padding:4px 8px; border-radius:4px; cursor:pointer; margin-left:auto;">Remove</button>' +
        "</div>" +
        '<div class="file-size-tag">Size: ~' + item.sizeKb + " KB (JPEG)</div>" +
        "</div>";

      container.appendChild(card);
    });

    container.querySelectorAll(".input-title").forEach(function (el) {
      el.addEventListener("change", function (e) {
        var i = parseInt(e.target.dataset.idx, 10);
        processedImages[i].title = e.target.value.trim();
      });
    });

    container.querySelectorAll(".input-w").forEach(function (el) {
      el.addEventListener("change", function (e) {
        var i = parseInt(e.target.dataset.idx, 10);
        processedImages[i].widthCm = parseFloat(e.target.value);
      });
    });

    container.querySelectorAll(".input-h").forEach(function (el) {
      el.addEventListener("change", function (e) {
        var i = parseInt(e.target.dataset.idx, 10);
        processedImages[i].heightCm = parseFloat(e.target.value);
      });
    });

    container.querySelectorAll(".btn-remove").forEach(function (el) {
      el.addEventListener("click", function (e) {
        var i = parseInt(e.currentTarget.dataset.idx, 10);
        processedImages.splice(i, 1);
        renderPreviews();
      });
    });

    toggleSubmitButtonVisibility();
  }

  function toggleSubmitButtonVisibility() {
    var existingCards = document.querySelectorAll(".nft-item-card");
    var btn = document.getElementById("btn-submit-pinata");
    if (btn) {
      btn.style.display =
        processedImages.length > 0 || existingCards.length > 0
          ? "block"
          : "none";
    }
  }

  window.toggleDeleteButton = function () {
    var checkboxes = document.querySelectorAll(".nft-checkbox:checked");
    var deleteBtn = document.getElementById("btn-delete-selected");
    var mintBtn = document.getElementById("btn-mint-selected");
    var displayStyle = checkboxes.length > 0 ? "inline-block" : "none";
    if (deleteBtn) deleteBtn.style.display = displayStyle;
    if (mintBtn) mintBtn.style.display = displayStyle;
  };

  window.deleteSelectedExistingNFTs = async function () {
    var checkboxes = document.querySelectorAll(".nft-checkbox:checked");
    if (!checkboxes.length) return;
    if (!confirm("Delete selected images?")) return;

    var username = getCurrentUser();
    var token = sessionStorage.getItem("session_token") || localStorage.getItem("session_token") || "";

    if (!username) {
      alert("Authorization missing.");
      return;
    }

    var loader = document.getElementById("upload-loader");
    if (loader) loader.innerText = "Deleting selected images from server...";

    var itemsToDelete = [];
    checkboxes.forEach(function (cb) {
      var card = cb.closest(".nft-item-card");
      if (card) {
        itemsToDelete.push({
          card: card,
          fileName: card.dataset.filename
        });
      }
    });

    for (var i = 0; i < itemsToDelete.length; i++) {
      var item = itemsToDelete[i];
      try {
        var res = await workerRequest(WORKER_URL + "/delete-image", {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
            ...(token ? { "Authorization": "Bearer " + token } : {})
          },
          body: JSON.stringify({
            username: username,
            token: token,
            session_token: token,
            fileName: item.fileName
          })
        });
        if (!res.ok) {
          console.warn("Failed to delete image from server:", item.fileName, res.text);
        }
      } catch (e) {
        console.error("Error deleting image:", e);
      }
      item.card.remove();
    }

    if (loader) loader.innerText = "";
    window.toggleDeleteButton();
    await processAndUploadDirect();
  };

  window.handleMintButtonAction = async function () {
    var checkboxes = document.querySelectorAll(".nft-checkbox:checked");
    if (!checkboxes.length) return;

    if (typeof ethers === "undefined" || !window.ethereum) {
      alert("Ethers library or Web3 wallet not detected.");
      return;
    }

    var loader = document.getElementById("upload-loader");
    loader.innerText = "Connecting to wallet and checking account...";

    try {
      var provider = new ethers.BrowserProvider(window.ethereum);
      await provider.send("eth_requestAccounts", []);
      var signer = await provider.getSigner();
      var connectedWallet = (await signer.getAddress()).toLowerCase();
      var expectedWallet = getLinkedWallet().toLowerCase();

      if (expectedWallet && connectedWallet !== expectedWallet) {
        alert("Error: Connected wallet does not match your linked account.");
        loader.innerText = "";
        return;
      }

      loader.innerText = "Preparing mint transaction...";

      var factoryContract = new ethers.Contract(
        FACTORY_CONTRACT_ADDRESS,
        FACTORY_ABI,
        signer
      );

      var namesArray = [];
      var urisArray = [];
      var pricesArray = [];

      var checkboxesArr = Array.from(checkboxes);

      for (var i = 0; i < checkboxesArr.length; i++) {
        var cb = checkboxesArr[i];
        var card = cb.closest(".nft-item-card");
        if (!card) continue;

        if (card.dataset.isminted === "true") {
          alert("One of the selected items is already minted on-chain!");
          loader.innerText = "";
          return;
        }

        var title = card.dataset.title || "NFTAsset";
        var folder =
          card.dataset.foldercid ||
          "collection_" + getCurrentUser();
        var file = card.dataset.filename;
        var baseFileName = file.substring(0, file.lastIndexOf(".")) || file;
        var finalWorkerUri =
          WORKER_URL +
          "/get-file?path=" +
          folder +
          "/" +
          baseFileName +
          "_metadata.json";

        var priceInput = card.querySelector(".mint-price-input");
        var priceVal =
          priceInput && priceInput.value.trim()
            ? priceInput.value.trim()
            : "1.0";

        namesArray.push(title);
        urisArray.push(finalWorkerUri);
        pricesArray.push(ethers.parseUnits(priceVal, 6));
      }

      var estimatedGas = await factoryContract.batchMintAndList.estimateGas(
        namesArray,
        urisArray,
        pricesArray
      );

      var tx = await factoryContract.batchMintAndList(
        namesArray,
        urisArray,
        pricesArray,
        { gasLimit: (estimatedGas * 140n) / 100n }
      );

      loader.innerText = "Transaction sent! Waiting for confirmation...";
      await tx.wait();

      loader.innerText =
        "\u2705 Successfully minted " + namesArray.length + " NFT(s)!";
      alert("Successfully minted " + namesArray.length + " NFT(s)!");

      loadExistingNFTs(getCurrentUser(), getLinkedWallet(), true);
    } catch (err) {
      console.error(err);
      loader.innerText = "Mint error: " + err.message;
    }
  };

  async function processAndUploadDirect() {
    if (isUploading) return;

    var loader = document.getElementById("upload-loader");
    var btnSubmitEl = document.getElementById("btn-submit-pinata");
    var username = getCurrentUser();
    var wallet = getLinkedWallet();

    if (!username) {
      alert("Authorization missing.");
      return;
    }

    isUploading = true;
    if (btnSubmitEl) {
      btnSubmitEl.disabled = true;
      btnSubmitEl.style.opacity = "0.6";
    }

    loader.innerText = "Forming package and uploading to Server...";

    var formData = new FormData();
    formData.append("username", username);
    formData.append("wallet", wallet);

    var newImagesMeta = processedImages.map(function (item, index) {
      var randomHash = generateRandomHash();
      var fileName = randomHash + ".jpg";
      formData.append("file_" + index, item.blob, fileName);
      return {
        title: item.title,
        fileName: fileName,
        width: item.widthCm,
        height: item.heightCm,
        isExisting: false
      };
    });

    var existingCards = document.querySelectorAll(".nft-item-card");
    var retainedExistingMeta = [];
    var targetFolderCid = window.lastKnownFolderCid;

    existingCards.forEach(function (card) {
      if (card.dataset.foldercid) targetFolderCid = card.dataset.foldercid;
      retainedExistingMeta.push({
        title: card.dataset.title,
        fileName: card.dataset.filename,
        width: parseFloat(card.dataset.width),
        height: parseFloat(card.dataset.height),
        isExisting: true,
        folderCid: card.dataset.foldercid
      });
    });

    var combined = newImagesMeta.concat(retainedExistingMeta);
    var uniqueMap = new Map();

    combined.forEach(function (img) {
      var key = (img.fileName || "").toLowerCase().trim();
      if (key && !uniqueMap.has(key)) uniqueMap.set(key, img);
    });

    var finalImagesPayload = Array.from(uniqueMap.values());
    formData.append("images", JSON.stringify(finalImagesPayload));
    if (targetFolderCid) formData.append("oldFolderCid", targetFolderCid);

    try {
      var response = await workerRequest(WORKER_URL, { method: "POST", body: formData });
      var resData = null;
      if (response.text) {
        try {
          resData = JSON.parse(response.text);
        } catch (parseErr) {
          resData = null;
        }
      }
      if (!response.ok) {
        throw new Error(
          (resData && resData.error) ||
          response.text ||
          ("Upload failed (HTTP " + response.status + ")")
        );
      }

      loader.innerText = "Successfully saved and updated!";
      processedImages = [];
      renderPreviews();
      await loadExistingNFTs(username, wallet, true);
    } catch (err) {
      console.error(err);
      loader.innerText = "Error: " + err.message;
    } finally {
      isUploading = false;
      if (btnSubmitEl) {
        btnSubmitEl.disabled = false;
        btnSubmitEl.style.opacity = "";
      }
    }
  }

  var btnSubmit = document.getElementById("btn-submit-pinata");
  if (btnSubmit) btnSubmit.addEventListener("click", processAndUploadDirect);

  var btnMint = document.getElementById("btn-mint-selected");
  if (btnMint) btnMint.addEventListener("click", window.handleMintButtonAction);

  var btnDelete = document.getElementById("btn-delete-selected");
  if (btnDelete) btnDelete.addEventListener("click", window.deleteSelectedExistingNFTs);
})();
</script>