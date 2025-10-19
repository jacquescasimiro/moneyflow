import React, { useState } from 'react';
import { View, Text, TextInput, TouchableOpacity, StyleSheet } from 'react-native';

export default function App() {
  const [loggedIn, setLoggedIn] = useState(false);
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  if (!loggedIn) {
    // Tela de Login
    return (
      <View style={styles.container}>
        <Text style={styles.logo}>💹 Moneyflow</Text>
        <Text style={styles.slogan}>Gestão inteligente das tuas finanças</Text>

        <TextInput
          style={styles.input}
          placeholder="Email"
          placeholderTextColor="#999"
          value={email}
          onChangeText={setEmail}
        />
        <TextInput
          style={styles.input}
          placeholder="Senha"
          placeholderTextColor="#999"
          secureTextEntry
          value={password}
          onChangeText={setPassword}
        />

        <TouchableOpacity
          style={styles.button}
          onPress={() => setLoggedIn(true)}
        >
          <Text style={styles.buttonText}>Entrar</Text>
        </TouchableOpacity>

        <TouchableOpacity style={styles.secondaryButton}>
          <Text style={styles.secondaryText}>Criar conta</Text>
        </TouchableOpacity>
      </View>
    );
  }

  // Dashboard após login
  return (
    <View style={styles.dashboard}>
      <Text style={styles.logo}>💹 Moneyflow</Text>
      <Text style={styles.welcome}>Bem-vindo(a)!</Text>

      <View style={styles.card}>
        <Text style={styles.label}>Saldo atual</Text>
        <Text style={styles.balance}>Kz 128,540.00</Text>
      </View>

      <View style={styles.row}>
        <View style={styles.smallCard}>
          <Text style={styles.label}>Entradas</Text>
          <Text style={styles.income}>+ Kz 45,000</Text>
        </View>
        <View style={styles.smallCard}>
          <Text style={styles.label}>Saídas</Text>
          <Text style={styles.expense}>- Kz 12,500</Text>
        </View>
      </View>

      <Text style={styles.chartTitle}>📊 Relatório financeiro (exemplo)</Text>
      <View style={styles.chart}>
        <View style={[styles.bar, { height: 60 }]} />
        <View style={[styles.bar, { height: 100 }]} />
        <View style={[styles.bar, { height: 40 }]} />
        <View style={[styles.bar, { height: 80 }]} />
      </View>

      <TouchableOpacity style={styles.logout} onPress={() => setLoggedIn(false)}>
        <Text style={styles.logoutText}>Sair</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#000',
    alignItems: 'center',
    justifyContent: 'center',
    padding: 20,
  },
  logo: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#00C37A',
    marginBottom: 10,
  },
  slogan: {
    color: '#ccc',
    fontSize: 14,
    marginBottom: 30,
  },
  input: {
    width: '90%',
    backgroundColor: '#111',
    borderColor: '#00C37A',
    borderWidth: 1,
    borderRadius: 8,
    padding: 10,
    color: '#fff',
    marginBottom: 12,
  },
  button: {
    backgroundColor: '#00C37A',
    paddingVertical: 12,
    paddingHorizontal: 60,
    borderRadius: 8,
    marginBottom: 10,
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
  },
  secondaryButton: {
    borderColor: '#00C37A',
    borderWidth: 1,
    paddingVertical: 10,
    paddingHorizontal: 50,
    borderRadius: 8,
  },
  secondaryText: {
    color: '#00C37A',
    fontSize: 16,
  },
  dashboard: {
    flex: 1,
    backgroundColor: '#000',
    padding: 20,
  },
  welcome: {
    color: '#ccc',
    marginBottom: 20,
  },
  card: {
    backgroundColor: '#111',
    borderRadius: 10,
    padding: 20,
    alignItems: 'center',
    marginBottom: 20,
  },
  label: {
    color: '#aaa',
  },
  balance: {
    color: '#00C37A',
    fontSize: 26,
    fontWeight: 'bold',
  },
  row: {
    flexDirection: 'row',
    justifyContent: 'space-between',
  },
  smallCard: {
    backgroundColor: '#111',
    borderRadius: 10,
    padding: 15,
    width: '48%',
  },
  income: {
    color: '#00C37A',
    fontWeight: 'bold',
  },
  expense: {
    color: '#F25C54',
    fontWeight: 'bold',
  },
  chartTitle: {
    color: '#ccc',
    marginTop: 25,
    marginBottom: 10,
  },
  chart: {
    flexDirection: 'row',
    justifyContent: 'space-around',
    alignItems: 'flex-end',
    height: 120,
    backgroundColor: '#111',
    borderRadius: 8,
    padding: 10,
  },
  bar: {
    width: 20,
    backgroundColor: '#00C37A',
    borderRadius: 4,
  },
  logout: {
    marginTop: 30,
    alignItems: 'center',
  },
  logoutText: {
    color: '#F25C54',
  },
});
