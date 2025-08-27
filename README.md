# 🏠 Emlak Portföy Management System

Modern ve kullanıcı dostu emlak portföy management platformu. Emlak görevlilerinin portföylerini etkili bir şekilde manage etmelerini sağlayan kapsamlı solution.

## 📋 Project Hakkında

Emlak Portföy Management System, emlak professionals'ların günlük business process'lerini digitalize eden modern bir platform'dur. System, emlak listing'lerinin management'i, customer tracking ve reporting gibi temel requirements'ları karşılar.

### ✨ Temel Features

- 🏢 **Emlak Management**: Detaylı emlak listing create, edit ve delete
- 📊 **Excel/CSV Import**: Bulk emlak data upload
- 📝 **Note System**: Her emlak için special notes ve tracking
- 🔍 **Advanced Search**: Filtering ve search features
- 📱 **Responsive Design**: Mobile ve desktop compatible interface
- 📈 **Dashboard**: Statistics ve summary information

## 🛠️ Technology Stack

### Backend
- **Java 21** (LTS)
- **Spring Boot 3.3+**
- **Spring Security** (JWT Authentication)
- **Spring Data JPA**
- **PostgreSQL 16**
- **Apache POI** (Excel operations)
- **Swagger/OpenAPI 3**
- **Testcontainers** (Integration tests)

### Frontend
- **Next.js 15** (App Router)
- **React 19**
- **TypeScript 5.6+**
- **Tailwind CSS 4.0**
- **Axios** (HTTP client)
- **React Hook Form**
- **React Query/TanStack Query**
- **Radix UI** (Components)

### DevOps & Tools
- **Docker & Docker Compose**
- **GitHub Actions** (CI/CD)
- **PostgreSQL 16** (Database)
- **Redis** (Caching)

## 🚀 Hızlı Başlangıç

### Prerequisites
- Java 21+
- Node.js 20+
- PostgreSQL 16+
- Docker (optional)

### 1. Repository Clone
```bash
git clone https://github.com/muhsin09/portfoy-yonetimi.git
cd portfoy-yonetimi
```

### 2. Docker ile Run (Recommended)
```bash
# Tüm services'leri start et
docker-compose up -d

# Application'a access
# Frontend: http://localhost:3000
# Backend: http://localhost:8080
# API Docs: http://localhost:8080/swagger-ui.html
```

### 3. Manual Setup

#### Backend
```bash
cd backend
./mvnw clean install
./mvnw spring-boot:run
```

#### Frontend
```bash
cd frontend
npm install
npm run dev
```

#### Database
```bash
# PostgreSQL setup ve database create
createdb emlak_portfoy_db
```

## 📁 Project Structure

```
portfoy-yonetimi/
├── backend/                    # Spring Boot Backend
│   ├── src/main/java/com/emlakportfoy/
│   │   ├── EmlakPortfoyApplication.java
│   │   ├── configuration/     # Configuration classes
│   │   ├── controller/        # REST Controllers
│   │   ├── service/          # Business Logic
│   │   ├── repository/       # Data Access Layer
│   │   ├── entity/           # JPA Entities
│   │   ├── dto/              # Data Transfer Objects
│   │   └── util/             # Utility classes
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   └── db/migration/     # Flyway migrations
│   └── pom.xml
├── frontend/                  # Next.js Frontend
│   ├── src/
│   │   ├── components/       # React Components
│   │   ├── app/              # App Router (Next.js 15)
│   │   ├── services/         # API Services
│   │   ├── utils/            # Utility functions
│   │   ├── hooks/            # Custom hooks
│   │   ├── types/            # TypeScript types
│   │   └── styles/           # Styling
│   ├── public/
│   └── package.json
├── docs/                     # Documentation
├── scripts/                  # Helper scripts
├── docker-compose.yml
└── README.md
```

## 🔧 Development Environment

### Environment Variables

#### Backend (.env)
```env
# Database
DATABASE_URL=jdbc:postgresql://localhost:5432/emlak_portfoy_db
DATABASE_USERNAME=emlak_user
DATABASE_PASSWORD=emlak_pass

# JWT Configuration
JWT_SECRET_KEY=your-jwt-secret-key-here
JWT_EXPIRATION_TIME=86400000

# File Upload
MAX_FILE_SIZE=10MB
UPLOAD_PATH=./uploads

# Redis Cache
REDIS_HOST=localhost
REDIS_PORT=6379
```

#### Frontend (.env.local)
```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080/api
NEXT_PUBLIC_APP_NAME=Emlak Portföy Management System
NEXT_PUBLIC_UPLOAD_MAX_SIZE=10485760
```

### Kod Standards

Bu project'te **Türkçe domain naming** ve **English technical naming** convention kullanılır:

#### Java Examples
```java
// Domain concepts - Türkçe
@Entity
public class Emlak {
    private String baslik;
    private BigDecimal fiyat;
    private EmlakTuru emlakTuru;
    
    // Technical methods - English
    public List<Emlak> findAllByUserId(Long userId) { }
    public ResponseEntity<EmlakDto> createEmlak(@RequestBody EmlakCreateRequest request) { }
}

@Service
public class EmlakService {
    // Domain methods - Türkçe
    public List<Emlak> tumEmliklariGetir() { }
    public Emlak emlakOlustur(EmlakCreateRequest request) { }
    
    // Technical methods - English
    private void validateEmlakData(EmlakCreateRequest request) { }
    private EmlakDto mapToDto(Emlak emlak) { }
}
```

#### React/TypeScript Examples
```tsx
// Domain concepts - Türkçe
interface EmlakData {
    id: number;
    baslik: string;
    fiyat: number;
    emlakTuru: EmlakTuru;
}

const EmlakListesi: React.FC = () => {
    const [emlaklar, setEmlaklar] = useState<EmlakData[]>([]);
    const [yukleniyor, setYukleniyor] = useState(false);
    
    // Technical functions - English
    const fetchEmlakList = useCallback(async () => {
        // Implementation
    }, []);
    
    const handleDeleteEmlak = useCallback((id: number) => {
        // Implementation
    }, []);
    
    return (
        <div className="emlak-listesi-container">
            {/* JSX content */}
        </div>
    );
};
```

## 🧪 Testing Strategy

### Backend Tests
```bash
cd backend
./mvnw test                    # Unit tests
./mvnw verify                  # Integration tests with Testcontainers
./mvnw test -Dtest.profile=e2e # E2E tests
```

### Frontend Tests
```bash
cd frontend
npm test                       # Unit tests with Jest
npm run test:e2e              # E2E tests with Playwright
npm run test:coverage         # Coverage report
```

## 📚 API Documentation

API documentation Swagger/OpenAPI ile auto-generate edilir:
- **Swagger UI**: `http://localhost:8080/swagger-ui.html`
- **OpenAPI JSON**: `http://localhost:8080/v3/api-docs`

### Main Endpoints

```
GET    /api/emlaklar                    # Get all properties
POST   /api/emlaklar                    # Create new property
GET    /api/emlaklar/{id}               # Get property by ID
PUT    /api/emlaklar/{id}               # Update property
DELETE /api/emlaklar/{id}               # Delete property
POST   /api/emlaklar/bulk-upload        # Excel/CSV upload
GET    /api/emlaklar/template           # Download template
```

## 🚀 Deployment

### Production Docker Setup
```bash
# Production build ve deploy
docker-compose -f docker-compose.prod.yml up -d
```

## 📈 Roadmap

### v1.0 (Current)
- ✅ Basic emlak CRUD operations
- ✅ Excel/CSV import functionality
- ✅ Note system implementation
- ✅ Search ve filtering

### v1.1 (Planned - Q2 2024)
- 🔄 Image upload ve gallery management
- 🔄 Email notification system
- 🔄 Advanced reporting features
- 🔄 Multi-user support

### v2.0 (Future - Q4 2024)
- 🔮 CRM integration
- 🔮 Mobile application
- 🔮 Appointment management
- 🔮 Microservices architecture migration

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/yeni-ozellik`)
3. Commit changes (`git commit -m 'feat: yeni özellik eklendi'`)
4. Push to branch (`git push origin feature/yeni-ozellik`)
5. Create Pull Request

### Development Rules
- Use Türkçe naming for domain concepts
- Use English naming for technical implementations
- Write comprehensive tests
- Follow TypeScript strict mode
- Use semantic commit messages

## 🐛 Bug Reporting

Bug bulduğunuzda [Issues](https://github.com/muhsin09/portfoy-yonetimi/issues) ile report edin:

1. Detailed bug description
2. Steps to reproduce
3. Expected behavior
4. System information (OS, Browser, etc.)
5. Screenshots (if applicable)

## 📄 License

Bu project [MIT License](LICENSE) altında licensed.

## 📞 Contact

- **Project Owner**: [Muhsin](https://github.com/muhsin09)
- **Issues**: [GitHub Issues](https://github.com/muhsin09/portfoy-yonetimi/issues)

---

⭐ Bu project'i beğendiyseniz star vermeyi unutmayın!

## 📊 Project Statistics

![GitHub stars](https://img.shields.io/github/stars/muhsin09/portfoy-yonetimi)
![GitHub forks](https://img.shields.io/github/forks/muhsin09/portfoy-yonetimi)
![GitHub issues](https://img.shields.io/github/issues/muhsin09/portfoy-yonetimi)
![GitHub license](https://img.shields.io/github/license/muhsin09/portfoy-yonetimi)
