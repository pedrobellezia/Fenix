<script setup lang="ts">
import { ref } from 'vue'
import TesteLayout from '../../components/BaseLayout.vue'

const testProps = ref({
  title: 'Meu Perfil',
  image: 'https://uxwing.com/wp-content/themes/uxwing/download/peoples-avatars/woman-user-circle-icon.png',
  description: 'Olá, eu sou a Bruna!',
  nome: 'Bruna',
  fase: 'acompanhamento',
  disponibilidade: 'online',
})
</script>

<template>
  <TesteLayout>
    <section class="profile-page">
      <header class="profile-header">
        <h2>{{ testProps.title }}</h2>
        <p>Atualize seus dados e mantenha sua rede de apoio informada sobre sua fase atual.</p>
      </header>

      <div class="profile-card">
        <div class="profile-avatar">
          <img :src="testProps.image" :alt="testProps.title">
          <button type="button">Alterar foto</button>
        </div>

        <form class="profile-form" action="" method="post">
          <label for="nome">Nome completo</label>
          <input id="nome" v-model="testProps.nome" type="text" placeholder="Nome">

          <div class="field-grid">
            <div>
              <label for="tratamento">Fase</label>
              <select id="tratamento" v-model="testProps.fase" name="tratamento">
                <option disabled value="">Selecione</option>
                <option value="diagnostico">Diagnóstico</option>
                <option value="consulta">Consulta Oncológica</option>
                <option value="cirurgia">Cirurgia</option>
                <option value="radioterapia">Radioterapia</option>
                <option value="quimioterapia">Quimioterapia</option>
                <option value="acompanhamento">Acompanhamento</option>
                <option value="remissao">Remissão</option>
              </select>
            </div>

            <div>
              <label for="disponibilidade">Disponibilidade</label>
              <select id="disponibilidade" v-model="testProps.disponibilidade" name="disponibilidade">
                <option disabled value="">Selecione</option>
                <option value="online">Online</option>
                <option value="offline">Offline</option>
                <option value="cepon">No CEPON</option>
              </select>
            </div>
          </div>

          <label for="descricao">Descrição</label>
          <textarea
            id="descricao"
            v-model="testProps.description"
            name="descricao"
            rows="6"
            placeholder="Escreva um pouco sobre você, seus interesses e o que espera encontrar na comunidade."
          />

          <button class="save-button" type="submit">Salvar alterações</button>
        </form>
      </div>
    </section>
  </TesteLayout>
</template>

<style scoped>
.profile-page {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.profile-header {
  background: linear-gradient(135deg, #10b981 0%, #0ea271 100%);
  box-shadow: 0 0.5rem 2rem rgba(16, 185, 129, 0.15);
  border-radius: 1rem;
  padding: 1.5rem;
  color: #fff;
}

.profile-header h2 {
  margin: 0 0 0.5rem;
}

.profile-header p {
  margin: 0;
  color: #d1fae5;
}

.profile-card {
  background: linear-gradient(135deg, #ecfdf5 0%, #d1fae5 100%);
  box-shadow: 0 0.5rem 2rem rgba(16, 185, 129, 0.15);
  border-radius: 1rem;
  padding: 1.5rem;
  display: grid;
  grid-template-columns: 180px 1fr;
  gap: 1.5rem;
  align-items: start;
}

.profile-avatar {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.profile-avatar img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 1rem;
  border: 3px solid #a7f3d0;
}

.profile-avatar button {
  all: unset;
  box-sizing: border-box;
  text-align: center;
  background-color: #fff;
  color: #047857;
  padding: 0.6rem;
  border-radius: 0.5rem;
  font-weight: 600;
  cursor: pointer;
}

.profile-form {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.profile-form label {
  font-weight: 600;
  color: #064e3b;
}

.profile-form input,
.profile-form select,
.profile-form textarea {
  border: 1px solid #a7f3d0;
  border-radius: 0.5rem;
  padding: 0.75rem;
  font-size: 0.95rem;
  outline: none;
  background-color: #fff;
}

.profile-form input:focus,
.profile-form select:focus,
.profile-form textarea:focus {
  border-color: #10b981;
  box-shadow: 0 0 0 2px rgba(16, 185, 129, 0.15);
}

.field-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.75rem;
}

.field-grid > div {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.save-button {
  all: unset;
  box-sizing: border-box;
  width: fit-content;
  padding: 0.75rem 1.25rem;
  border-radius: 0.625rem;
  background-color: #10b981;
  color: #fff;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s ease, background-color 0.2s ease;
}

.save-button:hover {
  background-color: #0d9a6c;
  transform: translateY(-1px);
}

@media (max-width: 768px) {
  .profile-card {
    grid-template-columns: 1fr;
  }

  .profile-avatar {
    max-width: 12rem;
  }

  .field-grid {
    grid-template-columns: 1fr;
  }
}
</style>
