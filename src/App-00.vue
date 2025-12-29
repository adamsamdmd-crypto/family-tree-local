<!--
  ===================================================================
  اسم الملف: App.vue
  المسار الكامل: ~/Documents/family-tree-local/src/App.vue
  الوصف: المكون الرئيسي لواجهة مستخدم شجرة العائلة
  الميزات المضافة:
    - دعم اختياري لـ: جد الأب (والد الأب) و جدة الأب (والدة الأب)
    - دعم اختياري لـ: جد الأم (والد الأم) و جدة الأم (والدة الأم)
    - عبارات توجيهية لطيفة لتشجيع إدخال الأجداد
    - الحفاظ على جميع الميزات السابقة (الأبناء، التحقق، التخزين المحلي)
  اللغة: واجهة المستخدم والتعليقات باللغة العربية
  المؤلف: أنت + مساعدك الذكي
  التاريخ: ديسمبر 2025
  ===================================================================
-->

<template>
  <div 
    dir="rtl" 
    style="font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; max-width: 800px; margin: 2rem auto; padding: 1rem; background-color: #fff; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1);"
  >
    <h1 style="text-align: center; color: #2c5530; margin-bottom: 1.5rem;">
      🌳 شجرة العائلة
    </h1>
    
    <!-- نموذج إدخال البيانات -->
    <div v-if="!currentUser" style="margin: 2rem 0;">
      <h2 style="color: #333;">أضف نفسك</h2>
      
      <!-- الاسم الثلاثي -->
      <label>الاسم الثلاثي:</label><br>
      <input 
        v-model="input.name" 
        style="width: 100%; padding: 0.5rem; margin: 0.5rem 0; border: 1px solid #ccc; border-radius: 4px; direction: rtl;" 
        placeholder="مثال: خالد أحمد محمد"
      ><br>
      
      <!-- الأب -->
      <label>اسم الأب:</label><br>
      <input 
        v-model="input.father" 
        style="width: 100%; padding: 0.5rem; margin: 0.5rem 0; border: 1px solid #ccc; border-radius: 4px; direction: rtl;" 
        placeholder="أحمد محمد علي"
      ><br>
      
      <!-- إذا تم إدخال اسم الأب، نعرض حقول الأجداد من جهة الأب -->
      <div v-if="input.father.trim()" style="background: #f0f8f0; padding: 1rem; border-radius: 6px; margin: 1rem 0;">
        <h4 style="margin-top: 0; color: #2c5530;">هل تعرف أجدادك من جهة والدك؟</h4>
        <label>جدك (والد والدك):</label><br>
        <input 
          v-model="input.grandfatherPaternal" 
          style="width: 100%; padding: 0.4rem; margin: 0.3rem 0; border: 1px solid #99c299; border-radius: 4px; direction: rtl;" 
          placeholder="محمد علي حسين"
        ><br>
        <label>جدتك (والدة والدك):</label><br>
        <input 
          v-model="input.grandmotherPaternal" 
          style="width: 100%; padding: 0.4rem; margin: 0.3rem 0; border: 1px solid #99c299; border-radius: 4px; direction: rtl;" 
          placeholder="خديجة عبد الله"
        >
      </div>
      
      <!-- الأم -->
      <label>اسم الأم:</label><br>
      <input 
        v-model="input.mother" 
        style="width: 100%; padding: 0.5rem; margin: 0.5rem 0; border: 1px solid #ccc; border-radius: 4px; direction: rtl;" 
        placeholder="فاطمة حسن عبد الله"
      ><br>
      
      <!-- إذا تم إدخال اسم الأم، نعرض حقول الأجداد من جهة الأم -->
      <div v-if="input.mother.trim()" style="background: #f0f0f8; padding: 1rem; border-radius: 6px; margin: 1rem 0;">
        <h4 style="margin-top: 0; color: #4a3d8e;">هل تعرف أجدادك من جهة والدتك؟</h4>
        <label>جدك (والد والدتك):</label><br>
        <input 
          v-model="input.grandfatherMaternal" 
          style="width: 100%; padding: 0.4rem; margin: 0.3rem 0; border: 1px solid #aaaaff; border-radius: 4px; direction: rtl;" 
          placeholder="حسن عبد الله"
        ><br>
        <label>جدتك (والدة والدتك):</label><br>
        <input 
          v-model="input.grandmotherMaternal" 
          style="width: 100%; padding: 0.4rem; margin: 0.3rem 0; border: 1px solid #aaaaff; border-radius: 4px; direction: rtl;" 
          placeholder="نعيمة سالم"
        >
      </div>
      
      <!-- الزوج/الزوجة -->
      <label>الزوج/الزوجة (اختياري):</label><br>
      <input 
        v-model="input.spouse" 
        style="width: 100%; padding: 0.5rem; margin: 0.5rem 0; border: 1px solid #ccc; border-radius: 4px; direction: rtl;" 
        placeholder="ليلى سامي ناصر"
      ><br>
      
      <!-- الأبناء -->
      <h3 style="margin-top: 1.5rem; color: #333;">الأبناء (اختياري)</h3>
      <div 
        v-for="(child, index) in input.children" 
        :key="index" 
        style="display: flex; margin-bottom: 0.5rem; align-items: center;"
      >
        <input 
          v-model="input.children[index]" 
          :placeholder="'الابن/الابنة ' + (index + 1)" 
          style="flex: 1; padding: 0.4rem; border: 1px solid #ccc; border-radius: 4px; direction: rtl; margin-left: 0.3rem;"
        >
        <button 
          @click="removeChild(index)" 
          style="background: #d9534f; color: white; border: none; padding: 0.2rem 0.5rem; border-radius: 4px; cursor: pointer;"
          title="حذف هذا الابن/الابنة"
        >
          -
        </button>
      </div>
      <button 
        @click="addChild" 
        style="background: #5cb85c; color: white; border: none; padding: 0.3rem 0.8rem; margin-top: 0.5rem; border-radius: 4px; cursor: pointer;"
      >
        + إضافة ابن/ابنة
      </button>
      
      <!-- زر الحفظ -->
      <div style="margin-top: 1.5rem;">
        <button 
          @click="savePerson" 
          style="background: #2c5530; color: white; border: none; padding: 0.7rem 1.5rem; cursor: pointer; border-radius: 4px; font-size: 1rem;"
        >
          حفظ وعرض الشجرة
        </button>
      </div>
    </div>

    <!-- عرض الشجرة -->
    <div v-else>
      <h2 style="color: #333;">شجرتك العائلية</h2>
      <div style="border: 1px solid #ccc; padding: 1rem; background: #f9f9f9; margin: 1rem 0; border-radius: 6px;">
        <p><strong>أنت:</strong> {{ currentUser.name }}</p>
        
        <div v-if="currentUser.father || currentUser.mother" style="margin-top: 0.8rem; padding-top: 0.8rem; border-top: 1px dashed #ddd;">
          <p v-if="currentUser.father"><strong>الأب:</strong> {{ currentUser.father }}</p>
          <p v-if="currentUser.grandfatherPaternal"><strong>جدك (من الأب):</strong> {{ currentUser.grandfatherPaternal }}</p>
          <p v-if="currentUser.grandmotherPaternal"><strong>جدتك (من الأب):</strong> {{ currentUser.grandmotherPaternal }}</p>
          
          <p v-if="currentUser.mother" style="margin-top: 0.5rem;"><strong>الأم:</strong> {{ currentUser.mother }}</p>
          <p v-if="currentUser.grandfatherMaternal"><strong>جدك (من الأم):</strong> {{ currentUser.grandfatherMaternal }}</p>
          <p v-if="currentUser.grandmotherMaternal"><strong>جدتك (من الأم):</strong> {{ currentUser.grandmotherMaternal }}</p>
        </div>
        
        <p v-if="currentUser.spouse" style="margin-top: 0.8rem; padding-top: 0.8rem; border-top: 1px dashed #ddd;">
          <strong>الزوج/الزوجة:</strong> {{ currentUser.spouse }}
        </p>
        
        <div v-if="currentUser.children && currentUser.children.length" style="margin-top: 0.8rem; padding-top: 0.8rem; border-top: 1px dashed #ddd;">
          <p><strong>الأبناء:</strong></p>
          <ul style="padding-right: 1.5rem; margin-top: 0.5rem;">
            <li v-for="(child, index) in currentUser.children" :key="index" style="margin-bottom: 0.3rem;">
              {{ child }}
            </li>
          </ul>
        </div>
      </div>
      
      <button 
        @click="editMode" 
        style="background: #555; color: white; border: none; padding: 0.5rem 1rem; cursor: pointer; border-radius: 4px;"
      >
        تعديل
      </button>
    </div>

    <footer style="margin-top: 3rem; text-align: center; color: #777; font-size: 0.9rem; border-top: 1px solid #eee; padding-top: 1rem;">
      النظام يعمل محليًّا — لا تُرسل بياناتك لأي مكان.  
      <br>جميع البيانات مخزّنة على جهازك فقط.
    </footer>
  </div>
</template>

<script>
// ===================================================================
// الجزء المنطقي: يدعم الآن 4 حقول إضافية للأجداد (جميعها اختيارية)
// الحقول الجديدة:
//   grandfatherPaternal, grandmotherPaternal
//   grandfatherMaternal, grandmotherMaternal
// ===================================================================

export default {
  name: 'FamilyTreeApp',

  data() {
    return {
      currentUser: null,
      input: {
        name: '',
        father: '',
        mother: '',
        spouse: '',
        children: [],
        // حقول الأجداد — جميعها اختيارية
        grandfatherPaternal: '',
        grandmotherPaternal: '',
        grandfatherMaternal: '',
        grandmotherMaternal: ''
      }
    }
  },

  methods: {
    addChild() {
      this.input.children.push('');
    },

    removeChild(index) {
      this.input.children.splice(index, 1);
    },

    savePerson() {
      if (!this.input.name.trim()) {
        alert('الرجاء إدخال اسمك الثلاثي');
        return;
      }
      if (this.input.name.length < 5) {
        alert('الاسم يجب أن يكون كاملاً (مثل: خالد أحمد محمد)');
        return;
      }

      const cleanChildren = this.input.children
        .map(c => c.trim())
        .filter(c => c !== '');

      this.currentUser = {
        ...this.input,
        children: cleanChildren
      };

      localStorage.setItem('familyTreeUser', JSON.stringify(this.currentUser));
    },

    editMode() {
      if (this.currentUser) {
        this.input = { ...this.currentUser };
        if (!Array.isArray(this.input.children)) {
          this.input.children = [];
        }
        this.currentUser = null;
      }
    }
  },

  mounted() {
    const saved = localStorage.getItem('familyTreeUser');
    if (saved) {
      try {
        const data = JSON.parse(saved);
        // تأكد من وجود حقول الأجداد (للمستخدمين القدامى)
        this.currentUser = {
          name: data.name || '',
          father: data.father || '',
          mother: data.mother || '',
          spouse: data.spouse || '',
          children: Array.isArray(data.children) ? data.children : [],
          grandfatherPaternal: data.grandfatherPaternal || '',
          grandmotherPaternal: data.grandmotherPaternal || '',
          grandfatherMaternal: data.grandfatherMaternal || '',
          grandmotherMaternal: data.grandmotherMaternal || ''
        };
      } catch (e) {
        console.warn('فشل في تحميل البيانات المحفوظة:', e);
        this.currentUser = null;
      }
    }
  }
}
</script>
