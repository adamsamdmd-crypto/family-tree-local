<!--
  ===================================================================
  اسم الملف: App.vue
  المسار الكامل: ~/Documents/family-tree-local/src/App.vue
  الوصف: الواجهة الشجرية التفاعلية الكاملة — بسيطة، جميلة، وعميقة
  الميزات المدعومة:
    - إدخال الأسماء مع سنوات الميلاد/الوفاة (اختياري)
    - دعم أجداد من جهة الأب (جد، جدة)
    - دعم أجداد من جهة الأم (جد، جدة)
    - الزوج/الزوجة مع سنواته/ـا
    - أبناء غير محدودين مع سنواتهم
    - وضع "عرض فقط" للمشاركة الآمنة
    - مسح البيانات (مع تأكيد)
    - تخزين محلي عبر localStorage
    - واجهة بصرية شجرية منظمة
  المؤلف: أنت + مساعدك الذكي
  التاريخ: ديسمبر 2025
  ===================================================================
-->

<template>
  <div 
    dir="rtl" 
    style="font-family: 'Scheherazade New', 'Amiri', 'Traditional Arabic', serif; background-color: #F8F4E9; min-height: 100vh; padding: 1rem;"
  >
    <!-- شريط العنوان -->
    <div style="text-align: center; padding: 1rem 0;">
      <h1 style="color: #3A6B35; font-size: 2rem; margin: 0; text-shadow: 1px 1px 2px rgba(0,0,0,0.1);">
        🌳 شجرة العائلة
      </h1>
    </div>

    <!-- زر العرض فقط (يظهر فقط عند وجود بيانات وليست في وضع العرض) -->
    <div v-if="currentUser && !viewOnly" style="text-align: center; margin-bottom: 1rem;">
      <button 
        @click="enterViewOnlyMode" 
        style="background: #5A9C6E; color: white; border: none; padding: 0.4rem 0.8rem; border-radius: 20px; cursor: pointer; font-size: 0.9rem; box-shadow: 0 2px 4px rgba(0,0,0,0.1);"
      >
        مشاركة كعرض فقط
      </button>
    </div>

    <!-- منطقة المحتوى الرئيسية -->
    <div style="max-width: 900px; margin: 0 auto; background: white; border-radius: 12px; padding: 1.5rem; box-shadow: 0 4px 12px rgba(0,0,0,0.08);">
      
      <!-- وضع الإدخال / التحرير -->
      <div v-if="!currentUser && !viewOnly">
        <div style="text-align: center; margin-bottom: 1.5rem; color: #8B6B45; font-size: 1.1rem;">
          <p>ابدأ بإدخال بياناتك لتُنبت شجرتك</p>
        </div>

        <!-- قسمك أنت -->
        <div style="background: #F9F7F0; padding: 1.2rem; border-radius: 10px; margin-bottom: 1.5rem; border: 1px solid #E0D6C9;">
          <label style="display: block; color: #3A6B35; margin-bottom: 0.4rem; font-weight: bold;">اسمك الثلاثي (إجباري)</label>
          <input 
            v-model="input.name" 
            style="width: 100%; padding: 0.6rem; border: 1px solid #D4C8B5; border-radius: 8px; direction: rtl; font-size: 1.1rem;"
            placeholder="مثال: خالد أحمد محمد"
          >
          
          <div style="display: flex; gap: 0.5rem; margin-top: 0.6rem;">
            <input 
              v-model="input.birthYear" 
              type="number" 
              min="1800" 
              max="2025"
              style="flex: 1; padding: 0.5rem; border: 1px solid #D4C8B5; border-radius: 8px; direction: ltr; text-align: center;"
              placeholder="سنة الميلاد"
            >
            <input 
              v-model="input.deathYear" 
              type="number" 
              min="1800" 
              max="2025"
              style="flex: 1; padding: 0.5rem; border: 1px solid #D4C8B5; border-radius: 8px; direction: ltr; text-align: center;"
              placeholder="سنة الوفاة"
            >
          </div>
        </div>

        <!-- قسم الوالدين -->
        <div style="display: flex; gap: 1rem; margin-bottom: 1.5rem; flex-wrap: wrap;">
          <!-- الأب -->
          <div style="flex: 1; min-width: 250px; background: #F0F8F0; padding: 1rem; border-radius: 10px; border: 1px solid #C8E6C9;">
            <label style="color: #2C5530; font-weight: bold;">اسم الأب (اختياري)</label>
            <input 
              v-model="input.father" 
              style="width: 100%; padding: 0.5rem; margin-top: 0.3rem; border: 1px solid #99C299; border-radius: 6px; direction: rtl;"
              placeholder="أحمد محمد علي"
            >
            <div style="display: flex; gap: 0.3rem; margin-top: 0.4rem;">
              <input 
                v-model="input.fatherBirthYear" 
                type="number" 
                style="flex: 1; padding: 0.3rem; border: 1px solid #99C299; border-radius: 4px; direction: ltr; text-align: center;"
                placeholder="ولد؟"
              >
              <input 
                v-model="input.fatherDeathYear" 
                type="number" 
                style="flex: 1; padding: 0.3rem; border: 1px solid #99C299; border-radius: 4px; direction: ltr; text-align: center;"
                placeholder="توفي؟"
              >
            </div>

            <!-- أجداد من جهة الأب -->
            <div v-if="input.father.trim()" style="margin-top: 1rem; padding-top: 0.8rem; border-top: 1px dashed #A5D6A7;">
              <label style="color: #1B5E20; font-weight: bold;">أجدادك من جهة والدك</label>
              <input 
                v-model="input.grandfatherPaternal" 
                style="width: 100%; padding: 0.4rem; margin: 0.3rem 0; border: 1px solid #A5D6A7; border-radius: 4px; direction: rtl;"
                placeholder="جدك (والد والدك)"
              ><br>
              <input 
                v-model="input.grandmotherPaternal" 
                style="width: 100%; padding: 0.4rem; margin: 0.3rem 0; border: 1px solid #A5D6A7; border-radius: 4px; direction: rtl;"
                placeholder="جدتك (والدة والدك)"
              >
            </div>
          </div>
          
          <!-- الأم -->
          <div style="flex: 1; min-width: 250px; background: #F0F0F8; padding: 1rem; border-radius: 10px; border: 1px solid #D1C4E9;">
            <label style="color: #4A3D8E; font-weight: bold;">اسم الأم (اختياري)</label>
            <input 
              v-model="input.mother" 
              style="width: 100%; padding: 0.5rem; margin-top: 0.3rem; border: 1px solid #AAAFFF; border-radius: 6px; direction: rtl;"
              placeholder="فاطمة حسن عبد الله"
            >
            <div style="display: flex; gap: 0.3rem; margin-top: 0.4rem;">
              <input 
                v-model="input.motherBirthYear" 
                type="number" 
                style="flex: 1; padding: 0.3rem; border: 1px solid #AAAFFF; border-radius: 4px; direction: ltr; text-align: center;"
                placeholder="ولدت؟"
              >
              <input 
                v-model="input.motherDeathYear" 
                type="number" 
                style="flex: 1; padding: 0.3rem; border: 1px solid #AAAFFF; border-radius: 4px; direction: ltr; text-align: center;"
                placeholder="توفيت؟"
              >
            </div>

            <!-- أجداد من جهة الأم -->
            <div v-if="input.mother.trim()" style="margin-top: 1rem; padding-top: 0.8rem; border-top: 1px dashed #90CAF9;">
              <label style="color: #0D47A1; font-weight: bold;">أجدادك من جهة والدتك</label>
              <input 
                v-model="input.grandfatherMaternal" 
                style="width: 100%; padding: 0.4rem; margin: 0.3rem 0; border: 1px solid #90CAF9; border-radius: 4px; direction: rtl;"
                placeholder="جدك (والد والدتك)"
              ><br>
              <input 
                v-model="input.grandmotherMaternal" 
                style="width: 100%; padding: 0.4rem; margin: 0.3rem 0; border: 1px solid #90CAF9; border-radius: 4px; direction: rtl;"
                placeholder="جدتك (والدة والدتك)"
              >
            </div>
          </div>
        </div>

        <!-- قسم الزوج/الزوجة -->
        <div style="margin-bottom: 1.5rem;">
          <label style="display: block; color: #7B1FA2; font-weight: bold; margin-bottom: 0.4rem;">الزوج/الزوجة (اختياري)</label>
          <input 
            v-model="input.spouse" 
            style="width: 100%; padding: 0.6rem; border: 1px solid #E1BEE7; border-radius: 8px; direction: rtl; font-size: 1.1rem;"
            placeholder="ليلى سامي ناصر"
          >
          <div style="display: flex; gap: 0.5rem; margin-top: 0.6rem;">
            <input 
              v-model="input.spouseBirthYear" 
              type="number" 
              min="1800" 
              max="2025"
              style="flex: 1; padding: 0.5rem; border: 1px solid #E1BEE7; border-radius: 8px; direction: ltr; text-align: center;"
              placeholder="سنة الميلاد"
            >
            <input 
              v-model="input.spouseDeathYear" 
              type="number" 
              min="1800" 
              max="2025"
              style="flex: 1; padding: 0.5rem; border: 1px solid #E1BEE7; border-radius: 8px; direction: ltr; text-align: center;"
              placeholder="سنة الوفاة"
            >
          </div>
        </div>

        <!-- قسم الأبناء -->
        <div style="margin-bottom: 1.5rem;">
          <h3 style="color: #FF8F00; margin-bottom: 0.8rem;">الأبناء (اختياري)</h3>
          <div 
            v-for="(child, index) in input.children" 
            :key="index" 
            style="display: flex; margin-bottom: 0.6rem; align-items: center; flex-wrap: wrap; gap: 0.4rem;"
          >
            <input 
              v-model="input.children[index].name" 
              :placeholder="'الابن/الابنة ' + (index + 1)" 
              style="flex: 1; min-width: 140px; padding: 0.5rem; border: 1px solid #FFE0B2; border-radius: 6px; direction: rtl;"
            >
            <input 
              v-model="input.children[index].birthYear" 
              type="number" 
              min="1800" 
              max="2025"
              style="width: 90px; padding: 0.5rem; border: 1px solid #FFE0B2; border-radius: 6px; direction: ltr; text-align: center;"
              placeholder="ولد؟"
            >
            <input 
              v-model="input.children[index].deathYear" 
              type="number" 
              min="1800" 
              max="2025"
              style="width: 90px; padding: 0.5rem; border: 1px solid #FFE0B2; border-radius: 6px; direction: ltr; text-align: center;"
              placeholder="توفي؟"
            >
            <button 
              @click="removeChild(index)" 
              style="background: #FF7043; color: white; border: none; padding: 0.3rem 0.6rem; border-radius: 6px; cursor: pointer;"
              title="حذف هذا الابن/الابنة"
            >
              -
            </button>
          </div>
          <button 
            @click="addChild" 
            style="background: #4CAF50; color: white; border: none; padding: 0.4rem 0.8rem; border-radius: 20px; cursor: pointer; margin-top: 0.3rem;"
          >
            + إضافة ابن/ابنة
          </button>
        </div>

        <!-- أزرار الحفظ والمسح -->
        <div style="text-align: center; margin-top: 1.5rem;">
          <button 
            @click="savePerson" 
            style="background: #3A6B35; color: white; border: none; padding: 0.8rem 2rem; border-radius: 30px; font-size: 1.1rem; cursor: pointer; box-shadow: 0 3px 6px rgba(58,107,53,0.3);"
          >
            غرسك شجرتك
          </button>
          <br>
          <button 
            @click="clearAll" 
            style="background: transparent; color: #d9534f; border: none; margin-top: 0.8rem; cursor: pointer; font-size: 0.95rem; font-weight: bold;"
          >
            🍂 مسح شجرتي بالكامل
          </button>
        </div>
      </div>

      <!-- عرض الشجرة (في وضع العرض العادي أو العرض فقط) -->
      <div v-else-if="displayData" style="text-align: center;">
        <div style="display: flex; flex-direction: column; align-items: center; gap: 2rem; padding: 1.5rem 0;">
          
          <!-- الجيل الثالث: الأجداد -->
          <div 
            v-if="displayData.grandfatherPaternal || displayData.grandmotherPaternal || displayData.grandfatherMaternal || displayData.grandmotherMaternal" 
            style="display: flex; gap: 2.5rem; flex-wrap: wrap; justify-content: center; max-width: 800px;"
          >
            <div 
              v-if="displayData.grandfatherPaternal" 
              style="background: #E8F5E9; padding: 0.7rem 1.1rem; border-radius: 12px; min-width: 130px; border: 1px solid #A5D6A7; box-shadow: 0 2px 4px rgba(0,0,0,0.05);"
            >
              <div style="font-weight: bold; color: #1B5E20; font-size: 0.95rem;">جدك (من الأب)</div>
              <div>{{ displayData.grandfatherPaternal }}</div>
            </div>
            <div 
              v-if="displayData.grandmotherPaternal" 
              style="background: #E8F5E9; padding: 0.7rem 1.1rem; border-radius: 12px; min-width: 130px; border: 1px solid #A5D6A7; box-shadow: 0 2px 4px rgba(0,0,0,0.05);"
            >
              <div style="font-weight: bold; color: #1B5E20; font-size: 0.95rem;">جدتك (من الأب)</div>
              <div>{{ displayData.grandmotherPaternal }}</div>
            </div>
            <div 
              v-if="displayData.grandfatherMaternal" 
              style="background: #E3F2FD; padding: 0.7rem 1.1rem; border-radius: 12px; min-width: 130px; border: 1px solid #90CAF9; box-shadow: 0 2px 4px rgba(0,0,0,0.05);"
            >
              <div style="font-weight: bold; color: #0D47A1; font-size: 0.95rem;">جدك (من الأم)</div>
              <div>{{ displayData.grandfatherMaternal }}</div>
            </div>
            <div 
              v-if="displayData.grandmotherMaternal" 
              style="background: #E3F2FD; padding: 0.7rem 1.1rem; border-radius: 12px; min-width: 130px; border: 1px solid #90CAF9; box-shadow: 0 2px 4px rgba(0,0,0,0.05);"
            >
              <div style="font-weight: bold; color: #0D47A1; font-size: 0.95rem;">جدتك (من الأم)</div>
              <div>{{ displayData.grandmotherMaternal }}</div>
            </div>
          </div>

          <!-- خط اتصال: الأجداد → الوالدان -->
          <div 
            v-if="displayData.grandfatherPaternal || displayData.grandmotherPaternal || displayData.grandfatherMaternal || displayData.grandmotherMaternal" 
            style="width: 2px; height: 20px; background: #8B6B45;"
          ></div>

          <!-- الجيل الثاني: الوالدان -->
          <div 
            v-if="displayData.father || displayData.mother" 
            style="display: flex; gap: 3.5rem; flex-wrap: wrap; justify-content: center;"
          >
            <div 
              v-if="displayData.father" 
              style="background: #F1F8E9; padding: 0.9rem 1.3rem; border-radius: 14px; min-width: 150px; border: 2px solid #81C784; box-shadow: 0 3px 6px rgba(0,0,0,0.1);"
            >
              <div style="font-weight: bold; color: #388E3C; font-size: 1.05rem;">الأب</div>
              <div>{{ formatPerson(displayData.father, displayData.fatherBirthYear, displayData.fatherDeathYear) }}</div>
            </div>
            <div 
              v-if="displayData.mother" 
              style="background: #E8F5FE; padding: 0.9rem 1.3rem; border-radius: 14px; min-width: 150px; border: 2px solid #64B5F6; box-shadow: 0 3px 6px rgba(0,0,0,0.1);"
            >
              <div style="font-weight: bold; color: #1976D2; font-size: 1.05rem;">الأم</div>
              <div>{{ formatPerson(displayData.mother, displayData.motherBirthYear, displayData.motherDeathYear) }}</div>
            </div>
          </div>

          <!-- خط اتصال: الوالدان → أنت -->
          <div 
            v-if="displayData.father || displayData.mother" 
            style="width: 2px; height: 20px; background: #8B6B45;"
          ></div>

          <!-- الجيل الأول: أنت -->
          <div 
            style="background: #FBE9D6; padding: 1.1rem 1.6rem; border-radius: 16px; min-width: 180px; border: 3px solid #FFA726; box-shadow: 0 4px 8px rgba(0,0,0,0.15);"
          >
            <div style="font-weight: bold; color: #E65100; font-size: 1.3rem;">أنت</div>
            <div style="font-size: 1.2rem;">{{ formatPerson(displayData.name, displayData.birthYear, displayData.deathYear) }}</div>
          </div>

          <!-- خط اتصال: أنت → الزوج -->
          <div 
            v-if="displayData.spouse" 
            style="width: 2px; height: 20px; background: #8B6B45;"
          ></div>

          <!-- الزوج/الزوجة -->
          <div 
            v-if="displayData.spouse" 
            style="background: #F3E5F5; padding: 0.9rem 1.3rem; border-radius: 14px; min-width: 150px; border: 2px solid #BA68C8; box-shadow: 0 3px 6px rgba(0,0,0,0.1);"
          >
            <div style="font-weight: bold; color: #7B1FA2; font-size: 1.05rem;">الزوج/الزوجة</div>
            <div>{{ formatPerson(displayData.spouse, displayData.spouseBirthYear, displayData.spouseDeathYear) }}</div>
          </div>

          <!-- خط اتصال: أنت → الأبناء -->
          <div 
            v-if="displayData.children && displayData.children.length" 
            style="width: 2px; height: 20px; background: #8B6B45;"
          ></div>

          <!-- الأبناء -->
          <div 
            v-if="displayData.children && displayData.children.length" 
            style="display: flex; gap: 1.2rem; flex-wrap: wrap; justify-content: center; max-width: 800px;"
          >
            <div 
              v-for="(child, index) in displayData.children" 
              :key="index"
              style="background: #FFF8E1; padding: 0.8rem 1.1rem; border-radius: 12px; min-width: 140px; border: 1px solid #FFD54F; box-shadow: 0 2px 4px rgba(0,0,0,0.05);"
            >
              <div style="font-weight: bold; color: #FF8F00; font-size: 0.95rem;">الابن/الابنة</div>
              <div>{{ formatPerson(child.name, child.birthYear, child.deathYear) }}</div>
            </div>
          </div>
        </div>

        <!-- زر التعديل (لا يظهر في وضع العرض فقط) -->
        <div v-if="!viewOnly" style="margin-top: 2rem;">
          <button 
            @click="editMode" 
            style="background: #8B6B45; color: white; border: none; padding: 0.7rem 2rem; border-radius: 30px; cursor: pointer; font-size: 1rem; box-shadow: 0 2px 5px rgba(0,0,0,0.1);"
          >
            تعديل شجرتي
          </button>
        </div>
      </div>
    </div>

    <!-- تذييل الصفحة -->
    <footer style="text-align: center; color: #8B6B45; font-size: 0.9rem; margin-top: 2rem; padding: 1rem;">
      <div v-if="!viewOnly">
        🌱 جميع البيانات مخزّنة على جهازك فقط — لا تُرسل لأي مكان.
      </div>
      <div v-else>
        <strong>وضع العرض فقط</strong> — للمشاركة المؤقتة دون تعديل.
      </div>
    </footer>
  </div>
</template>

<script>
// ===================================================================
// الجزء المنطقي الكامل — متوافق مع localStorage ويدعم جميع الحقول
// ===================================================================
export default {
  name: 'FamilyTreeApp',

  data() {
    return {
      currentUser: null,
      viewOnly: false,
      viewOnlyData: null,
      input: {
        name: '',
        birthYear: '',
        deathYear: '',
        father: '',
        fatherBirthYear: '',
        fatherDeathYear: '',
        mother: '',
        motherBirthYear: '',
        motherDeathYear: '',
        spouse: '',
        spouseBirthYear: '',
        spouseDeathYear: '',
        children: [],
        grandfatherPaternal: '',
        grandmotherPaternal: '',
        grandfatherMaternal: '',
        grandmotherMaternal: ''
      }
    }
  },

  computed: {
    // لتسهيل الوصول إلى البيانات المعروضة (سواء currentUser أو viewOnlyData)
    displayData() {
      return this.viewOnly ? this.viewOnlyData : this.currentUser;
    }
  },

  methods: {
    // دالة لتنسيق عرض الشخص مع سنوات الميلاد والوفاة
    formatPerson(name, birth, death) {
      if (!name) return '';
      let result = name;
      const b = birth?.toString().trim();
      const d = death?.toString().trim();
      if (b || d) {
        result += ' (';
        if (b) result += b;
        if (d) result += '–' + d;
        else if (b) result += '– ';
        result += ')';
      }
      return result;
    },

    // إضافة طفل جديد
    addChild() {
      this.input.children.push({ name: '', birthYear: '', deathYear: '' });
    },

    // حذف طفل
    removeChild(index) {
      this.input.children.splice(index, 1);
    },

    // حفظ البيانات
    savePerson() {
      if (!this.input.name.trim()) {
        alert('الرجاء إدخال اسمك الثلاثي');
        return;
      }
      if (this.input.name.length < 5) {
        alert('الاسم يجب أن يكون كاملاً (مثل: خالد أحمد محمد)');
        return;
      }

      this.currentUser = { ...this.input };
      localStorage.setItem('familyTreeUser', JSON.stringify(this.currentUser));
    },

    // العودة لوضع التعديل
    editMode() {
      if (this.currentUser) {
        this.input = { ...this.currentUser };
        if (!Array.isArray(this.input.children)) {
          this.input.children = [];
        }
        this.currentUser = null;
      }
    },

    // مسح جميع البيانات (مع تأكيد)
    clearAll() {
      if (confirm('هل أنت متأكد؟ سيتم حذف جميع بيانات شجرتك من هذا الجهاز نهائيًّا.')) {
        localStorage.removeItem('familyTreeUser');
        this.currentUser = null;
        this.input = {
          name: '', birthYear: '', deathYear: '',
          father: '', fatherBirthYear: '', fatherDeathYear: '',
          mother: '', motherBirthYear: '', motherDeathYear: '',
          spouse: '', spouseBirthYear: '', spouseDeathYear: '',
          children: [],
          grandfatherPaternal: '', grandmotherPaternal: '',
          grandfatherMaternal: '', grandmotherMaternal: ''
        };
      }
    },

    // تفعيل وضع العرض فقط
    enterViewOnlyMode() {
      this.viewOnly = true;
      this.viewOnlyData = this.currentUser;
    }
  },

  // عند تحميل الصفحة، نحاول استرجاع البيانات
  mounted() {
    const saved = localStorage.getItem('familyTreeUser');
    if (saved) {
      try {
        const data = JSON.parse(saved);
        this.currentUser = {
          name: data.name || '',
          birthYear: data.birthYear || '',
          deathYear: data.deathYear || '',
          father: data.father || '',
          fatherBirthYear: data.fatherBirthYear || '',
          fatherDeathYear: data.fatherDeathYear || '',
          mother: data.mother || '',
          motherBirthYear: data.motherBirthYear || '',
          motherDeathYear: data.motherDeathYear || '',
          spouse: data.spouse || '',
          spouseBirthYear: data.spouseBirthYear || '',
          spouseDeathYear: data.spouseDeathYear || '',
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

<!-- تحميل خط عربي جميل -->
<style>
@import url('https://fonts.googleapis.com/css2?family=Scheherazade+New:wght@400;700&display=swap');
</style>
