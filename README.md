import requests
import subprocess
import json
import urllib.parse

def check_vulnerable_packages(requirements_file='requirements.txt'):
    """
   
    """
    try:
        with open(requirements_file, 'r') as f:
            packages = f.readlines()
        
        vulnerable_packages = []
        
        for package in packages:
            package = package.strip()
            if '==' in package:
                name, version = package.split('==')
                
                # هنا يمكن إضافة فحص ضد قواعد بيانات الثغرات
                # مثل NVD أو مكتبات بايثون الأمنية
                if is_package_vulnerable(name, version):
                    vulnerable_packages.append((name, version))
        
        return vulnerable_packages
        
    except FileNotFoundError:
        print(f"ملف {requirements_file} غير موجود")
        return []

def is_package_vulnerable(package_name, version):
    """
    دالة للتحقق من وجود ثغرات في إصدار معين
    (هذه مجرد مثال تعليمي)
    """
    # في التطبيق الفعلي، يمكن الاتصال بقاعدة بيانات الثغرات
    known_vulnerabilities = {
        'requests': ['2.25.0', '2.26.0'],
        'django': ['3.2.0', '3.2.1']
    }
    
    if package_name in known_vulnerabilities:
        if version in known_vulnerabilities[package_name]:
            return True
    
    return False

def scan_dependencies():
    """
    مسح تبعيات المشروع
    """
    try:
        result = subprocess.run(['pip', 'list', '--format=json'], 
                              capture_output=True, text=True)
        packages = json.loads(result.stdout)
        
        print("=== التبعيات المثبتة ===")
        for package in packages:
            print(f"{package['name']} == {package['version']}")
            
    except Exception as e:
        print(f"خطأ في مسح التبعيات: {e}")

if __name__ == "__main__":
    print("بدء الفحص الأمني...")
    
    # مسح التبعيات
    scan_dependencies()
    
    # فحص المكتبات المعرضة للثغرات
    vulnerable = check_vulnerable_packages()
    
    if vulnerable:
        print("\n=== المكتبات المعرضة للثغرات ===")
        for package, version in vulnerable:
            print(f"⚠️  {package} - الإصدار: {version}")
    else:
        print("\n✅ لم يتم العثور على مكتبات معرضة للثغرات")
