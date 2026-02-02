// ===== Header / Mobile Menu =====
const menuBtn = document.getElementById("menuBtn");
const mobileNav = document.getElementById("mobileNav");
const year = document.getElementById("year");
const sendBtn = document.getElementById("sendBtn");
const formHint = document.getElementById("formHint");

if (year) year.textContent = new Date().getFullYear();

if (menuBtn && mobileNav) {
  menuBtn.addEventListener("click", () => {
    const isOpen = mobileNav.style.display === "flex";
    mobileNav.style.display = isOpen ? "none" : "flex";
  });

  mobileNav.querySelectorAll("a").forEach((a) => {
    a.addEventListener("click", () => (mobileNav.style.display = "none"));
  });
}

// ===== Fake Contact Submit =====
if (sendBtn && formHint) {
  sendBtn.addEventListener("click", () => {
    formHint.textContent = "تم الإرسال شكلياً ✅ (اربطه بإيميل/واتساب/Backend إذا تريد).";
  });
}

// ===== Social Links (Facebook + Instagram جاهزين، والباقي فاضي) =====
const SOCIAL = {
  instagram: {
    web: "https://www.instagram.com/youness_m_h?igsh=MTkzbmlpNXgxem5seA==",
    app: "instagram://user?username=youness_m_h"
  },
  facebook: {
    web: "https://www.facebook.com/share/1DJSdu6MXz/",
    app: "" // Deeplink فيسبوك غالباً يحتاجID؛ نتركه فاضي الآن
  },

  // اتركها فاضية إلى حين تعبئتها
  tiktok: { web: "", app: "" },
  youtube: { web: "", app: "" },
  x: { web: "", app: "" },
  linkedin: { web: "", app: "" }
};

// محاولة فتح التطبيق، وإن ما فيه Deeplink أو فشل: افتح الويب
function openAppOrWeb(appUrl, webUrl) {
  if (!webUrl) return;

  // ما عندنا Deeplink -> افتح الويب مباشرة
  if (!appUrl) {
    window.open(webUrl, "_blank", "noopener,noreferrer");
    return;
  }

  const start = Date.now();
  window.location.href = appUrl;

  setTimeout(() => {
    const elapsed = Date.now() - start;
    if (elapsed < 1200) window.open(webUrl, "_blank", "noopener,noreferrer");
  }, 900);
}

// تفعيل أزرار السوشيال: لو الرابط فاضي نخليه Disabled
document.querySelectorAll(".socialCard").forEach((btn) => {
  const key = btn.getAttribute("data-app");
  const cfg = SOCIAL[key];

  if (!cfg || !cfg.web) {
    btn.classList.add("isDisabled");
    btn.setAttribute("aria-disabled", "true");
    btn.addEventListener("click", () => alert("قريباً… أضف رابط الحساب لاحقاً ✅"));
    return;
  }

  btn.addEventListener("click", () => openAppOrWeb(cfg.app, cfg.web));
});
