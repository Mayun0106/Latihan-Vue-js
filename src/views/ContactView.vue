<template>
  <section class="stagger-fade py-10 text-center space-y-8 border-t border-slate-800/50">
    <h2 class="text-4xl font-bold text-white">Contact</h2>
    <p class="max-w-2xl mx-auto text-slate-400 leading-relaxed">
      If you're interested in discussing a project, internship, or collaboration opportunity, please reach out via the contact details below.
    </p>
    <div class="space-y-2 text-slate-400">
      <p>Email: <span class="text-teal-300">mayunparthas@gmail.com</span></p>
      <p>Instagram: <a href="https://instagram.com/mayunpartha" target="_blank" rel="noopener" class="text-teal-300 hover:text-teal-200">@mayunpartha</a></p>
      <p>WhatsApp: <a href="https://wa.me/6282145827553" target="_blank" rel="noopener" class="text-teal-300 hover:text-teal-200">+62 821-4582-7553</a></p>
    </div>
  </section>
</template>

<style scoped>
.stagger-fade {
  opacity: 0;
  animation: fade-in-up 0.7s ease forwards;
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
