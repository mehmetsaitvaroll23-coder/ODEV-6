"use strict";
const themeToggle = document.querySelector("#themeToggle");
const likeButton = document.querySelector("#likeButton");
const likeCount = document.querySelector("#likeCount");
const form = document.querySelector("#contactForm");
const status = document.querySelector("#formStatus");
const nameField = document.querySelector("#name");
const emailField = document.querySelector("#email");
const messageField = document.querySelector("#message");
let liked = false;

// Body'deki "dark" sınıfını açıp kapatarak karanlık ve aydınlık tema arasında geçiş yapar;
// karanlık moddayken düğme yazısını "Aydınlık mod", aydınlık moddayken "Karanlık mod" yapar.
// aria-pressed niteliğini güncelleyerek ekran okuyuculara düğmenin aktif durumunu bildirir.
function toggleTheme() {
  const dark = document.body.classList.toggle("dark");
  if (dark) {
    themeToggle.textContent = "Aydınlık mod";
  } else {
    themeToggle.textContent = "Karanlık mod";
  }
  themeToggle.setAttribute("aria-pressed", String(dark));
}

// "liked" değişkeni sayfanın o an beğenilip beğenilmediğini true veya false olarak tutar; "liked =
// !liked" satırı düğmeye her basıldığında bu durumu tersine çevirir.
// Duruma göre sayfada hem beğeni sayacı ("1 beğeni" / "0 beğeni") hem de düğmenin yazısı
// ("Beğeniyi geri al" / "Beğen") değişir.
function toggleLike() {
  liked = !liked;
  if (liked) {
    likeCount.textContent = "1 beğeni";
    likeButton.textContent = "Beğeniyi geri al";
  } else {
    likeCount.textContent = "0 beğeni";
    likeButton.textContent = "Beğen";
  }
  likeButton.setAttribute("aria-pressed", String(liked));
}

// Hatalı kutuyu seçmek için "field", gösterilecek uyarıyı almak için "message" parametresi
// kullanılır; aria-invalid="true" ile alanın hatalı olduğu belirtilir ve uyarı durum metnine
// yazılır.
// field.focus() imleci doğrudan o kutuya odaklayarak kullanıcının hatayı hemen düzeltmesini
// kolaylaştırır.
function showError(field, message) {
  field.setAttribute("aria-invalid", "true");
  status.textContent = message;
  field.focus();
}

// event.preventDefault() formun varsayılan gönderimle sayfayı yenilemesini engeller; uyarılar
// ekranda kalır ve form yalnızca tarayıcı içinde kontrol edilir.
// trim() girilen metinlerin başındaki ve sonundaki boşlukları temizler; yalnızca boşluktan oluşan
// girdileri yakalar ve uzunluk kontrolünü doğru yapar.
// if / else if / else zinciri sırasıyla ad (1–60 karakter), e-posta (geçerli biçim, en çok 120
// karakter) ve mesaj (1–500 karakter) alanlarını denetler; hata yoksa veri kaydetmeden başarı
// mesajı gösterir ve formu sıfırlar.
function validateForm(event) {
  event.preventDefault();
  for (const field of [nameField, emailField, messageField]) {
    field.removeAttribute("aria-invalid");
  }
  const name = nameField.value.trim();
  const email = emailField.value.trim();
  const message = messageField.value.trim();
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!name || name.length > 60) {
    showError(nameField, "1–60 karakterlik örnek ad girin.");
  } else if (!emailPattern.test(email) || email.length > 120) {
    showError(emailField, "Geçerli örnek e-posta girin: ornek@example.com");
  } else if (!message || message.length > 500) {
    showError(messageField, "1–500 karakterlik örnek mesaj girin.");
  } else {
    status.textContent = "Doğrulama başarılı. Veri gönderilmedi veya kaydedilmedi.";
    form.reset();
  }
}

themeToggle.addEventListener("click", toggleTheme);
likeButton.addEventListener("click", toggleLike);
form.addEventListener("submit", validateForm);

// Dinleyiciler hazır olduğunda gönderim düğmesini etkinleştirir.
form.querySelector(".gonder-buton").disabled = false;
