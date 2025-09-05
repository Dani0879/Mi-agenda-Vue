<template>
  <div class="container">
    <h2>Mi Agenda - Lista de contactos</h2>
    <div class="search-bar">
      <input v-model="search" @input="onSearch" placeholder="buscar..." />
      <button @click="onSearch" class="btn-search">Buscar</button>
      <button v-if="search" @click="clearSearch" class="btn-clear">Limpiar</button>
    </div>
    <div v-if="search && filteredContacts.length === 0" class="msg-error">
      Pruebe otra palabra
    </div>
    <div class="results">
      <h3>Lista de Resultados - {{ filteredContacts.length }}</h3>
      <table>
        <thead>
          <tr>
            <th>Foto</th>
            <th>Nombres</th>
            <th>numero</th>
            <th>correo</th>
            <th>acción</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(contact, index) in filteredContacts" :key="contact.id">
            <td>{{ index + 1 }}</td>
            <td>{{ contact.name }}</td>
            <td>{{ contact.phone }}</td>
            <td>{{ contact.email }}</td>
            <td>
              <button @click="editContact(contact)" class="btn-edit">Editar</button>
              <button @click="deleteContact(contact)" class="btn-delete">Eliminar</button>
              <span class="confirm-group">
                <button
                  @click="confirmDelete(contact, true)"
                  :class="['btn-confirm', contact.confirm === true ? 'active' : '']"
                >Si</button>
                <button
                  @click="confirmDelete(contact, false)"
                  :class="['btn-confirm', contact.confirm === false ? 'active' : '']"
                >No</button>
              </span>
            </td>
          </tr>
          <tr v-if="filteredContacts.length === 0">
            <td colspan="5" class="msg-error">No se encontró resultados</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      search: '',
      contacts: [
        { id: 1, name: 'Monkey D. Luffy', phone: '1254874569', email: 'reypirata@gmail.com', confirm: null },
        { id: 2, name: 'Roronoa Zoro', phone: '1254874570', email: 'cazadorpiratas@gmail.com', confirm: null },
        { id: 3, name: 'Nami', phone: '1254874571', email: 'navegante@gmail.com', confirm: null },
        { id: 4, name: 'Usopp', phone: '1254874572', email: 'francotirador@gmail.com', confirm: null },
        { id: 5, name: 'Sanji', phone: '1254874573', email: 'cocinero@gmail.com', confirm: null },
        { id: 6, name: 'Tony Tony Chopper', phone: '1254874574', email: 'doctor@gmail.com', confirm: null },
        { id: 7, name: 'Nico Robin', phone: '1254874575', email: 'arqueologa@gmail.com', confirm: null },
        { id: 8, name: 'Franky', phone: '1254874576', email: 'carpintero@gmail.com', confirm: null },
        { id: 9, name: 'Brook', phone: '1254874577', email: 'musico@gmail.com', confirm: null },
        { id: 10, name: 'Jinbe', phone: '1254874578', email: 'timonel@gmail.com', confirm: null },
      ],
    };
  },
  computed: {
    filteredContacts() {
      if (!this.search) return this.contacts;
      return this.contacts.filter(c =>
        c.name.toLowerCase().includes(this.search.toLowerCase()) ||
        c.phone.includes(this.search) ||
        c.email.toLowerCase().includes(this.search.toLowerCase())
      );
    },
  },
  methods: {
    onSearch() {
      // La búsqueda se actualiza automáticamente por v-model y computed
    },
    clearSearch() {
      this.search = '';
    },
    editContact(contact) {
      alert('Editar: ' + contact.name);
    },
    deleteContact(contact) {
      alert('Eliminar: ' + contact.name);
    },
    confirmDelete(contact, value) {
      contact.confirm = value;
    },
  },
};
</script>

<style scoped>
.container {
  background: #181f2a;
  color: #fff;
  padding: 40px;
  border-radius: 10px;
  width: 700px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}
.search-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}
input {
  padding: 6px;
  border-radius: 4px;
  border: none;
  width: 180px;
}
.btn-search {
  background: #2563eb;
  color: #fff;
  border: none;
  padding: 6px 16px;
  border-radius: 4px;
  cursor: pointer;
}
.btn-clear {
  background: #2563eb;
  color: #fff;
  border: none;
  padding: 6px 16px;
  border-radius: 4px;
  cursor: pointer;
}
.results {
  margin-top: 20px;
}
table {
  width: 100%;
  border-collapse: collapse;
  background: #181f2a;
}
th, td {
  padding: 10px;
  border-bottom: 1px solid #2d3748;
  text-align: left;
}
th {
  color: #fff;
  font-weight: bold;
}
.btn-edit {
  background: #7c3aed;
  color: #fff;
  border: none;
  padding: 6px 12px;
  border-radius: 20px;
  margin-right: 5px;
  cursor: pointer;
}
.btn-delete {
  background: #ef4444;
  color: #fff;
  border: none;
  padding: 6px 12px;
  border-radius: 20px;
  margin-right: 5px;
  cursor: pointer;
}
.confirm-group {
  display: inline-block;
  margin-left: 10px;
}
.btn-confirm {
  background: #6b7280;
  color: #fff;
  border: none;
  padding: 4px 12px;
  border-radius: 20px;
  margin-right: 2px;
  cursor: pointer;
  font-size: 14px;
}
.btn-confirm.active {
  background: #2563eb;
}
.msg-error {
  color: #ef4444;
  text-align: center;
  margin: 10px 0;
}
</style>
