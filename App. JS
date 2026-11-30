import React, { useState, useEffect } from 'react';
import {
  View, Text, ScrollView, TouchableOpacity,
  TextInput, StyleSheet, StatusBar
} from 'react-native';

const services = [
  'نقل الركاب',
  'نقل الشحنات',
  'خدمات الحفريات',
  'خدمات المياه',
  'حجز الفنادق',
  'السيارات السياحية',
  'حجوزات الطيران'
];

export default function App() {
  const [time, setTime] = useState(new Date());
  const [selected, setSelected] = useState('');
  const [details, setDetails] = useState('');
  const [orders, setOrders] = useState([]);

  useEffect(() => {
    const timer = setInterval(() => setTime(new Date()), 1000);
    return () => clearInterval(timer);
  }, []);

  const addOrder = () => {
    if (!selected || !details.trim()) return;

    setOrders([
      ...orders,
      {
        id: Date.now(),
        service: selected,
        details,
        payment: 'نقداً'
      }
    ]);

    setDetails('');
    setSelected('');
    alert('تم تسجيل طلبك بنجاح');
  };

  return (
    <View style={styles.container}>
      <StatusBar backgroundColor="#0756A5" barStyle="light-content" />

      <View style={styles.header}>
        <Text style={styles.logo}>أراكم</Text>
        <Text style={styles.date}>
          {time.toLocaleDateString('ar-JO')}
        </Text>
        <Text style={styles.date}>
          {time.toLocaleTimeString('ar-JO')}
        </Text>
      </View>

      <ScrollView>
        <View style={styles.hero}>
          <Text style={styles.heroTitle}>أهلاً بك في أراكم</Text>
          <Text style={styles.heroText}>
            خدماتك وحجوزاتك في مكان واحد
          </Text>
        </View>

        <Text style={styles.heading}>خدماتنا</Text>

        <View style={styles.grid}>
          {services.map((service) => (
            <TouchableOpacity
              key={service}
              style={[
                styles.service,
                selected === service && styles.selected
              ]}
              onPress={() => setSelected(service)}
            >
              <Text style={styles.serviceText}>{service}</Text>
            </TouchableOpacity>
          ))}
        </View>

        <Text style={styles.heading}>اطلب خدمتك</Text>

        <Text style={styles.label}>الخدمة المختارة</Text>
        <Text style={styles.value}>
          {selected || 'اختر خدمة من القائمة أعلاه'}
        </Text>

        <Text style={styles.label}>تفاصيل الطلب</Text>
        <TextInput
          style={styles.input}
          placeholder="اكتب تفاصيل طلبك هنا"
          value={details}
          onChangeText={setDetails}
          multiline
          textAlign="right"
        />

        <Text style={styles.payment}>طريقة الدفع: نقداً فقط</Text>

        <TouchableOpacity style={styles.button} onPress={addOrder}>
          <Text style={styles.buttonText}>إرسال الطلب</Text>
        </TouchableOpacity>

        <Text style={styles.heading}>طلباتي</Text>

        {orders.map((order) => (
          <View key={order.id} style={styles.order}>
            <Text style={styles.serviceText}>{order.service}</Text>
            <Text>{order.details}</Text>
            <Text>الدفع: {order.payment}</Text>
          </View>
        ))}

        <Text style={styles.footer}>
          أراكم — خدمات متعددة في تطبيق واحد
        </Text>
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F3F7FC'
  },
  header: {
    backgroundColor: '#0756A5',
    padding: 18,
    alignItems: 'center'
  },
  logo: {
    color: 'white',
    fontSize: 30,
    fontWeight: 'bold'
  },
  date: {
    color: 'white',
    marginTop: 5
  },
  hero: {
    backgroundColor: '#DCEBFA',
    margin: 15,
    padding: 25,
    borderRadius: 15,
    alignItems: 'center'
  },
  heroTitle: {
    fontSize: 24,
    color: '#0756A5',
    fontWeight: 'bold'
  },
  heroText: {
    marginTop: 8,
    color: '#333'
  },
  heading: {
    fontSize: 21,
    fontWeight: 'bold',
    color: '#0756A5',
    margin: 15,
    textAlign: 'right'
  },
  grid: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'center'
  },
  service: {
    backgroundColor: 'white',
    width: '43%',
    margin: '2%',
    padding: 18,
    borderRadius: 12,
    alignItems: 'center',
    elevation: 2
  },
  selected: {
    backgroundColor: '#CDE4FF',
    borderWidth: 1,
    borderColor: '#0756A5'
  },
  serviceText: {
    color: '#0756A5',
    fontWeight: 'bold',
    textAlign: 'center'
  },
  label: {
    marginHorizontal: 18,
    marginTop: 10,
    textAlign: 'right',
    fontWeight: 'bold'
  },
  value: {
    backgroundColor: 'white',
    padding: 14,
    marginHorizontal: 15,
    textAlign: 'right',
    borderRadius: 8
  },
  input: {
    backgroundColor: 'white',
    margin: 15,
    padding: 15,
    minHeight: 90,
    borderRadius: 10,
    textAlignVertical: 'top'
  },
  payment: {
    textAlign: 'right',
    marginHorizontal: 18,
    color: '#0756A5',
    fontWeight: 'bold'
  },
  button: {
    backgroundColor: '#0756A5',
    margin: 18,
    padding: 16,
    borderRadius: 10,
    alignItems: 'center'
  },
  buttonText: {
    color: 'white',
    fontSize: 17,
    fontWeight: 'bold'
  },
  order: {
    backgroundColor: 'white',
    padding: 15,
    marginHorizontal: 15,
    marginVertical: 5,
    borderRadius: 10
  },
  footer: {
    textAlign: 'center',
    padding: 25,
    color: '#777'
  }
});
